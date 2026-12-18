# Audio Input Pipeline: Push-to-Talk Capture & Local STT Design

Draft v0.1 · Dec 18, 2026 · @Kevin · Task OST-106 (Sprint 1)

## Overview

The `audio` module captures spoken user commands on Linux/GNOME and converts them into clean text commands for `src/ui/agent/`. Instead of continuous Voice Activity Detection (VAD), the pipeline uses **Push-to-Talk (PTT)** triggered by a global keybind and a **lightweight, pre-loaded local STT model** to keep end-to-end transcription latency **under 1 second** with zero idle inference cost.

> **Repo layout note:** `docs/UIAgent.md` and `docs/Sprint.html` refer to this component as `ui/audio`. In the `src/` package layout (`pyproject.toml`), it lives at [`src/audio/`](../src/audio/main.py).

---

## Pipeline Architecture

```text
[Global Keybind: Hold F9]
        │
        ├─ key DOWN ──▶ Gate mic ring-buffer ON (pre-warmed 16 kHz mono stream)
        │
        └─ key UP   ──▶ Freeze PCM buffer (in-memory numpy float32, no disk I/O)
                              │
                              ▼
                    [Duration & RMS Guard] ──(< 150 ms or silence)──▶ AudioCommand(ok=False)
                              │
                              ▼ (valid speech)
                    [Local STT Engine: faster-whisper]
                    (pre-loaded int8 model, greedy decoding, < 1s)
                              │
                              ▼
                    [Text Normalization]
                              │
                              ▼
                    AudioCommand(text=..., ok=True) ──▶ src/ui/agent/
```

### Design Principles (Aligned with `docs/UIAgent.md`)

1. **Ports and Adapters (`typing.Protocol`):** Triggering (`PTTListener`), capture (`AudioCapture`), and transcription (`STTEngine`) sit behind `Protocol` interfaces so each stage can be swapped or faked in unit tests without hardware or model downloads.
2. **Value-returning contract:** Expected edge cases (accidental tap, empty audio, missing mic) return an `AudioCommand` with `ok=False` and a structured `error` code instead of raising exceptions into the agent loop.
3. **Zero critical-path overhead:** Both the PortAudio input stream and the quantized STT model are initialized once at startup. On key release, audio stays in memory as a `numpy` array and goes straight into inference with no WAV file round-trip.

### Proposed Module Layout

```text
src/audio/
  types.py      # AudioConfig, AudioChunk, AudioCommand (shared contract)
  ptt.py        # Push-to-talk keybind listeners (evdev primary + CLI/IPC fallback)
  capture.py    # 16 kHz mono sounddevice InputStream buffer
  stt.py        # STTEngine Protocol + FasterWhisperSTT adapter
  main.py       # AudioPipeline facade, create(), and standalone CLI prototype (OST-107)
```

---

## 1. Triggering: Push-to-Talk (PTT)

### Why Push-to-Talk Instead of VAD

| Concern | Continuous VAD | Push-to-Talk (Chosen) |
| --- | --- | --- |
| Background noise / false triggers | Prone to trigger on ambient speech or TTS | Only records while user holds key |
| End-of-speech latency | Adds 500–800 ms silence tail wait | Stops immediately on key release |
| Idle CPU / battery | Runs VAD model on every 30 ms frame | Zero inference while idle |
| Command boundaries | Can split mid-pause on longer instructions | User explicitly frames the full command |

### Keybinding Strategy on Linux / GNOME

On **GNOME Wayland** (default on modern Linux desktops), standard X11 global hotkey libraries (`pynput`, `keyboard` without root) cannot capture key press/release events when another application window has focus.

To support true **hold-to-talk** across both Wayland and X11 without running the agent as `root`:

1. **Primary (`evdev` listener):** Reads kernel input events from `/dev/input/event*` via `python-evdev`.
   - Captures both `KEY_DOWN` (`value == 1`) and `KEY_UP` (`value == 0`) globally regardless of active window or display server (Wayland/X11).
   - Ignores key auto-repeat events (`value == 2`).
   - Requires the user to be in the `input` group (no `sudo` at runtime).
2. **Fallback (`terminal` / `toggle` mode):** For environments without `input` group access (CI, containers, locked-down machines):
   - **Terminal PTT:** Hold/press `Enter` or `Space` in the terminal running `audio`.
   - **GNOME Custom Shortcut Toggle:** A GNOME shortcut (`gsettings`) sends `SIGUSR1` (or writes to a local Unix socket) to toggle recording start/stop if hold-to-release is unavailable.

### Default Keybind & Guards

- **Default keybind:** `KEY_F9` (configurable via `AudioConfig.ptt_key`, e.g. `KEY_RIGHTCTRL` or `KEY_PAUSE`). Chosen to avoid collisions with GNOME Shell (`Super`), desktop shortcuts (`Alt+Tab`), and IDE/input-method chords (`Ctrl+Space`).
- **Minimum hold guard (`150 ms`):** Releases shorter than `150 ms` are discarded as accidental taps (`error="too_short"`).
- **Maximum utterance cap (`15 s` default, configurable to `30 s`):** Auto-stops and transcribes if held past the limit to bound memory and STT latency.
- **Pre/post-roll padding:** Keep a tiny `100 ms` pre-roll ring buffer so the first syllable is never clipped right as the key is pressed.

---

## 2. Microphone Capture

- **Library:** `sounddevice` (PortAudio Python wrapper) backed by PipeWire/PulseAudio on Linux.
- **Audio format:** `16,000 Hz`, `1` channel (mono), `float32` in `[-1.0, 1.0]`.
  - Matches the native sample rate and dtype expected by Whisper/CTranslate2, eliminating resampling overhead.
- **Pre-warmed stream:** Opening a PortAudio stream takes ~50–150 ms. Keeping the `InputStream` open while the pipeline is active (dropping frames when `is_recording == False`, appending chunks when `is_recording == True`) makes PTT start latency effectively `< 5 ms`.
- **Silence / energy check:** Before invoking STT, compute peak/RMS amplitude on the captured buffer; near-zero frames (muted mic or empty hold) short-circuit immediately with `error="no_speech"`.

---

## 3. Lightweight Local STT Engine (< 1s Target)

### Engine & Model Choice

**Primary engine:** [`faster-whisper`](https://github.com/SYSTRAN/faster-whisper) (CTranslate2 runtime).

**Recommended model:** **`distil-small.en`** (`Systran/faster-distil-whisper-small.en`), with **`base.en`** as the low-resource CPU fallback.

| Model | Params | Disk (int8) | Typical CPU Latency (2–5s cmd) | Typical GPU Latency | Accuracy for UI Commands |
| --- | --- | --- | --- | --- | --- |
| `tiny.en` | 39M | ~45 MB | ~100–200 ms | < 50 ms | Fair (misses app names) |
| `base.en` | 74M | ~80 MB | ~180–350 ms | < 60 ms | Good (fast CPU fallback) |
| **`distil-small.en`** (default) | 166M | ~175 MB | **~300–650 ms** | **< 100 ms** | **High** (near `small.en` accuracy) |
| `small.en` | 244M | ~250 MB | ~700–1300 ms | ~100–150 ms | High (can exceed 1s on CPU) |

### Why `faster-whisper` (`distil-small.en`) Fits Ostrich

1. **Sub-1-second local inference:** With CTranslate2 `int8` quantization on x86_64 CPU (or `float16` on CUDA if available), a typical 2–5 second desktop command ("Open Firefox and search for weather") transcribes in **~300–650 ms**.
2. **Pre-loaded in memory:** The `WhisperModel` is instantiated once on startup (~1–2s one-time load), never per utterance.
3. **Domain biasing via `initial_prompt`:** Short UI vocabulary hints (e.g. `"Click, type, open, scroll, close, Firefox, Terminal, Settings, Save, Cancel"`) improve accuracy on UI labels and app names with negligible latency cost.
4. **Latency-tuned decoding parameters:**
   - `task="transcribe"` (English UI commands; optional `task="translate"` with multilingual `base`/`small` if non-English speech must be translated to English)
   - `language="en"` (skips 30s language-detection overhead)
   - `beam_size=1` (greedy decoding; fastest path under 1s)
   - `vad_filter=False` (unnecessary because PTT already bounds speech)
   - `condition_on_previous_text=False` (each command is independent)
   - `without_timestamps=True` (skip timestamp token generation)

### Latency Budget (Key Release -> `AudioCommand`)

| Stage | Target Budget |
| --- | --- |
| Key-up detection + buffer freeze | < 10 ms |
| RMS / duration guard + array concat | < 5 ms |
| `faster-whisper` (`distil-small.en`, `int8`, CPU) | 300–650 ms |
| Text normalization + `AudioCommand` build | < 5 ms |
| **Total key-release-to-text latency** | **~320–670 ms (< 1s)** |

> If a target machine has an older CPU and `distil-small.en` exceeds 800 ms, switching `AudioConfig.model_size = "base.en"` keeps latency under 400 ms with no code changes.

---

## 4. Interface & Output Contract to `ui/agent`

All data structures and ports live in `src/audio/types.py` and `src/audio/main.py`, matching the `Protocol` + frozen `@dataclass` conventions in `docs/UIAgent.md`.

### Shared Schema (`src/audio/types.py`)

```python
from dataclasses import dataclass
from typing import Literal

AudioError = Literal[
    "too_short",
    "no_speech",
    "mic_unavailable",
    "ptt_unavailable",
    "stt_error",
]

@dataclass(frozen=True)
class AudioConfig:
    sample_rate: int = 16_000
    channels: int = 1
    ptt_key: str = "KEY_F9"
    ptt_backend: Literal["evdev", "terminal", "toggle"] = "evdev"
    min_duration_ms: int = 150
    max_duration_ms: int = 15_000
    pre_roll_ms: int = 100
    rms_threshold: float = 0.005
    model_size: str = "distil-small.en"
    device: Literal["auto", "cpu", "cuda"] = "auto"
    compute_type: Literal["int8", "float16", "auto"] = "int8"
    language: str = "en"
    task: Literal["transcribe", "translate"] = "transcribe"
    initial_prompt: str | None = (
        "UI voice command: open, click, type, press, scroll, close, save."
    )

@dataclass(frozen=True)
class AudioCommand:
    text: str                      # Normalized command text passed to ui/agent
    raw_text: str                  # Unmodified STT output
    language: str                  # Configured or detected ISO language code
    confidence: float              # Mean segment probability proxy in [0.0, 1.0]
    duration_ms: int               # Captured audio duration in ms
    stt_ms: int                    # STT inference time in ms
    timestamp: float               # Unix epoch timestamp when recording ended
    ok: bool = True
    error: AudioError | None = None
```

### Component Protocols & Pipeline Facade (`src/audio/main.py`)

```python
from collections.abc import Iterator
from typing import Protocol
import numpy as np

class PTTListener(Protocol):
    def wait_for_utterance_trigger(self) -> tuple[float, float]: ...
    def close(self) -> None: ...

class STTEngine(Protocol):
    def transcribe(self, audio: np.ndarray, sample_rate: int) -> tuple[str, float, str]: ...

class AudioInput(Protocol):
    def listen_once(self) -> AudioCommand: ...
    def stream(self) -> Iterator[AudioCommand]: ...
    def close(self) -> None: ...
```

### Text Normalization Rules

Before populating `AudioCommand.text`, raw STT output is lightly cleaned:
1. Strip leading/trailing whitespace and collapse repeated spaces.
2. Drop known Whisper silence hallucinations (e.g., empty string, lone punctuation, `"Thank you."` on near-silent clips below `rms_threshold`).
3. Preserve casing and punctuation for `type` commands (e.g. `"Type hello world"` stays readable for the LLM planner in `src/ui/agent/`).

### Sprint 2 Integration with `src/ui/agent/`

In Sprint 2, `src/ui/agent/main.py` consumes `AudioInput` as the goal source without knowing anything about `sounddevice`, `evdev`, or `faster-whisper`:

```python
from audio.main import create as create_audio

audio = create_audio()  # loads config, warms mic stream & STT model once
try:
    for cmd in audio.stream():
        if not cmd.ok or not cmd.text:
            continue  # accidental tap / silence — stay ready for next PTT press
        # Pass cmd.text as the user goal to the UI Agent loop
        agent.run(goal=cmd.text)
finally:
    audio.close()
```

---

## 5. Dependencies, Permissions & Linux/GNOME Setup

### Python Dependencies (`pyproject.toml`)

Add via `uv`:

```bash
uv add sounddevice numpy faster-whisper evdev
```

| Package | Role | Notes |
| --- | --- | --- |
| `sounddevice` | Mic capture via PortAudio | Requires system `libportaudio2` |
| `numpy` | In-memory PCM buffer (`float32`) | Zero-copy conversion to `faster-whisper` |
| `faster-whisper` | Local CTranslate2 Whisper inference | Pulls `ctranslate2`, `huggingface-hub`, `tokenizers` |
| `evdev` | Wayland/X11 global key press/release | Linux-only (`sys_platform == "linux"`) |

### System Packages (Linux / GNOME)

- **Debian / Ubuntu:**
  ```bash
  sudo apt update
  sudo apt install -y libportaudio2 portaudio19-dev pipewire-pulse
  ```
- **Fedora:**
  ```bash
  sudo dnf install -y portaudio portaudio-devel pipewire-pulseaudio
  ```

### Linux & GNOME Permissions

1. **Global Push-to-Talk (`evdev` on Wayland/X11):**
   `evdev` reads `/dev/input/event*`, which is restricted to the `input` group by default on Linux.
   ```bash
   sudo usermod -aG input "$USER"
   # Log out and log back in (or reboot) for group membership to take effect
   ```
   - Verify access without root: `ls -l /dev/input/event*` should show group `input` with `rw` permissions, and `uv run python -c "import evdev; print(len(evdev.list_devices()))"` should return `> 0`.
   - If `input` group access is unavailable, pass `ptt_backend="terminal"` or `"toggle"` in `AudioConfig` (no elevated permissions needed).

2. **Microphone Access (GNOME + PipeWire):**
   - Ensure microphone access is enabled in **GNOME Settings -> Privacy & Security -> Microphone**.
   - Confirm a working default input source:
     ```bash
     pactl get-default-source
     pactl list short sources
     ```

3. **First-Run Model Download (Offline After First Run):**
   - `faster-whisper` downloads `Systran/faster-distil-whisper-small.en` (~175 MB) on first startup to `~/.cache/huggingface/hub/`.
   - Subsequent runs work fully offline with zero network calls.

---

## Acceptance Mapping (`OST-106` & Handoff to `OST-107`)

| `OST-106` Requirement | Covered By |
| --- | --- |
| Audio pipeline architecture (mic capture, PTT, STT choice) | Sections 1–3 (`sounddevice` 16 kHz mono + `evdev` PTT + `faster-whisper` `distil-small.en`) |
| Interface & schema passed to `ui/agent` | Section 4 (`AudioConfig`, `AudioCommand`, `AudioInput` Protocol, Sprint 2 integration snippet) |
| Dependencies & Linux/GNOME permissions/setup | Section 5 (`uv add ...`, `libportaudio2`, `input` group for Wayland PTT, PipeWire mic check) |

**Next (`OST-107`):** Implement `src/audio/` (`types.py`, `capture.py`, `ptt.py`, `stt.py`, `main.py`) with a runnable CLI (`uv run python -m audio.main`) that benchmarks and logs live `< 1s` push-to-talk transcription output on Linux.
