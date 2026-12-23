<div align="center">

<img src="avatar.png" width="140" alt="Jarvis Desktop Orb" />

# Jarvis — Local Voice AI Assistant

**A low-latency, local-first voice assistant with neural VAD, streaming speech synthesis, deterministic tool routing, and an audio-reactive desktop orb.**

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](#prerequisites)
[![STT: faster-whisper](https://img.shields.io/badge/STT-faster--whisper-8A2BE2)](#how-it-works)
[![LLM: Ollama](https://img.shields.io/badge/LLM-Ollama%20(llama3.2)-FF6F00?logo=ollama&logoColor=white)](#how-it-works)
[![TTS: Kokoro](https://img.shields.io/badge/TTS-Kokoro%20(af__heart)-FF69B4)](#how-it-works)
[![Hardware: MPS | CUDA | CPU](https://img.shields.io/badge/Hardware-MPS%20%7C%20CUDA%20%7C%20CPU-blue)](#hardware-requirements)

[Quick Start](#quick-start) • [How It Works](#how-it-works) • [Configuration & Modes](#configuration--cli-flags) • [Tools & Customization](#tools--customization) • [Project Structure](#project-structure) • [Docker](#docker-linux) • [Troubleshooting](#troubleshooting)

</div>

---

## Overview

Jarvis lets you have natural spoken conversations with a local LLM on your own machine—no cloud speech APIs required.

- **Local Voice Pipeline**: Microphone capture (`sounddevice`), speech detection (`silero-vad`), transcription (`faster-whisper`), reasoning (`ollama`), and voice synthesis (`kokoro`) all run on your hardware.
- **Overlapping Streaming**: As Ollama streams tokens, Jarvis splits complete sentences on the fly and immediately starts synthesizing and playing speech while the rest of the reply is still being generated.
- **Echo-Safe Barge-In**: You can interrupt Jarvis mid-sentence by speaking over it (or by pressing `Enter` in the terminal), while dynamic amplitude gating keeps Jarvis from transcribing its own speakers.
- **Desktop Orb Widget**: A lightweight, draggable `200×200` floating avatar visually reflects `IDLE`, `LISTENING`, `THINKING`, and `SPEAKING` states in real time.

---

## Quick Start

Follow these steps to get Jarvis running locally in a few minutes.

### Prerequisites

- **Python 3.11+** (with `tkinter` enabled—included by default on macOS/Windows Python installers)
- **[Ollama](https://ollama.com/)** installed locally
- A working **microphone and speakers** (or headphones)

### 1. Clone the Repository

```bash
git clone https://github.com/saikrishnaallam/jarvis_ai.git
cd jarvis_ai
```

### 2. Install System Audio Dependencies

Jarvis uses PortAudio (via `sounddevice`) for audio I/O and `espeak-ng` for Kokoro phonemization.

- **macOS (Homebrew)**
  ```bash
  brew install portaudio espeak-ng
  ```

- **Linux (Debian / Ubuntu / Pop!_OS)**
  ```bash
  sudo apt-get update && sudo apt-get install -y \
      portaudio19-dev \
      alsa-utils \
      libasound2-dev \
      espeak-ng \
      python3-tk
  ```

### 3. Create a Virtual Environment & Install Python Packages

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Start Ollama & Pull the Model

If the Ollama app isn't already running in the background, start the server in a separate terminal:

```bash
ollama serve
```

Then pull the default model (`llama3.2`):

```bash
ollama pull llama3.2
```

### 5. Verify & Launch

Run the unit tests (optional, no microphone or Ollama server required) or test the desktop orb UI before starting the full assistant:

```bash
# Run unit tests
python -m unittest test_jarvis.py

# Preview the floating orb animations standalone (optional)
python ui_engine.py

# Launch Jarvis
python main.py
```

> **macOS Note**: On your first run, macOS will ask for microphone access for your terminal or IDE—grant permission so Jarvis can capture audio.

---

## How It Works

Jarvis connects five asynchronous stages over `asyncio` queues, isolating blocking GUI, audio callback, and ML inference work across dedicated threads:

```mermaid
flowchart LR
    Mic["🎙️ Mic (16kHz)"] --> VAD["⚡ Silero VAD\n(32ms chunks)"]
    VAD -->|"Speech >= 0.5s"| STT["👂 faster-whisper\n(base.en)"]
    STT --> LLM["🧠 Ollama\n(llama3.2)"]
    LLM <-->|"Keyword Router"| Tools["🛠️ Python Tools"]
    LLM -->|"Sentence Stream"| TTS["🔊 Kokoro TTS\n(24kHz)"]
    TTS --> Speaker["📢 Speakers"]
    Speaker -.->|"Peak Amp"| Orb["🔮 Desktop Orb"]
    Speaker -.->|"Echo Lock"| VAD
```

### Step-by-Step Lifecycle of a Conversation Turn

1. **Audio Capture & Endpointing (`audio_engine.py`)**
   - `sounddevice.InputStream` captures `16 kHz` mono `float32` audio in `32 ms` (`512`-sample) chunks.
   - `silero-vad` scores each chunk (`speech_prob > 0.5`). Once speech stops for `0.35s`, the buffered utterance is sent to STT and the orb transitions to `THINKING`.
2. **Speech Transcription (`stt_engine.py`)**
   - Clips shorter than `0.5s` are discarded as clicks/noise.
   - `faster-whisper` transcribes the audio in a worker thread using `beam_size=1`, `language="en"`, `vad_filter=False` (already endpointed by Silero), and `int8` on CPU (or `float16` on GPU).
3. **LLM Reasoning & Sentence Chunking (`llm_engine.py`)**
   - Maintains a 20-message rolling conversation buffer (system prompt + last 19 messages).
   - Streams from Ollama with `temperature=0.0`, `num_ctx=1024`, and `num_predict=50` for short, spoken-friendly replies.
   - Flushes complete sentences to TTS immediately at `(?<!\d)[.!?]\s` boundaries while ignoring raw JSON blocks.
4. **Speech Synthesis & Playback (`tts_engine.py`)**
   - Kokoro (`KPipeline(lang_code='a')`, voice `af_heart`, `speed=1.1`) auto-selects `cuda`, Apple Silicon `mps`, or `cpu`.
   - Synthesized `24 kHz` chunks stream into a non-blocking `sounddevice.OutputStream` (`blocksize=4096`) while computing live peak amplitude (`np.max(np.abs(chunk))`).
5. **Desktop Orb UI (`ui_engine.py`)**
   - Runs on the main thread (`~30 FPS`, `33 ms` tick) and can be dragged anywhere on screen:
     - **IDLE**: White breathing ring (`#ffffff`)
     - **LISTENING**: Concentric cyan/blue pulsing rings (`#00f0ff`, `#00a8ff`)
     - **THINKING**: Shifting purple/magenta rings (`#bd00ff`, `#bf57ff`)
     - **SPEAKING**: Green/teal rings (`#00ff66`, `#00ffcc`) with `0.9x–1.3x` avatar scaling synced to TTS peak amplitude

### Echo Suppression & Barge-In

To prevent speaker playback from looping back into the mic without external hardware AEC, `smart` mode compares the mic chunk's peak amplitude $A_{\text{mic}} = \max(|x_{\text{mic}}|)$ against the active speaker output's peak amplitude $A_{\text{speaker}} = \max(|x_{\text{speaker}}|)$:

$$\text{Lock}_{\text{mic}} = A_{\text{mic}} < \max\left(0.08,\; 1.5 \times A_{\text{speaker}}\right)$$

- While Jarvis speaks, quiet room reflections are ignored, followed by a `0.35s` post-playback cooldown.
- Speaking clearly above the threshold triggers `barge_in_event`, immediately halting LLM streaming and clearing the TTS playback queue.
- You can also press **`Enter`** in the terminal at any time to interrupt Jarvis manually.

---

## Configuration & CLI Flags

### Barge-In Modes

```bash
# Default: peak-amplitude echo gating + 0.35s cooldown (best for speakers)
python main.py --barge-in smart

# Full-duplex open mic with no echo lock or cooldown (best for headphones)
python main.py --barge-in headphones

# Half-duplex: mic is locked completely while Jarvis is speaking
python main.py --barge-in disabled
```

### Selecting a Whisper STT Model

Default is `base.en`. Swap to another `faster-whisper` model size (`tiny.en`, `base.en`, `small.en`, `medium.en`) as needed:

```bash
python main.py --stt-model small.en
```

### Changing the LLM Model or Voice

- **LLM Model**: Edit `model_name="llama3.2"` in [llm_engine.py](llm_engine.py) (e.g., `qwen2.5` or another Ollama tool-capable model you have pulled).
- **TTS Voice / Speed**: Edit `self.voice = 'af_heart'` or `speed=1.1` in [tts_engine.py](tts_engine.py).

---

## Tools & Customization

Before calling Ollama, `LLMEngine.get_relevant_tools()` inspects the user's transcript for keywords so only relevant tools are exposed—preventing small local models from hallucinating unnecessary tool calls.

| Tool Function | Status | Trigger Examples | Data Source |
| :--- | :--- | :--- | :--- |
| `search_web` | Live | *"What is Tesla's stock price?"*, *"Who won yesterday?"*, *"Who is the prime minister..."* | DuckDuckGo (`duckduckgo_search`) + Yahoo Finance chart API (`TSLA`, `AAPL`, `MSFT`, `GOOGL`, `AMZN`, `NVDA`, `META`, `NFLX`, `AMD`, `INTC`) |
| `get_latest_news` | Live | *"What is the breaking news?"*, *"What happened today?"* | Google News RSS feed (top 4 headlines) |
| `get_current_time` | Live | *"What time is it?"*, *"What day is it?"* | Local system clock (`%I:%M %p`) |
| `search_wikipedia` | Live (registered) | Wikipedia REST lookup helper | Wikipedia Search & REST Summary API |
| `get_weather` | Stub | *"What's the weather in Tokyo?"* | Returns simulated conditions—replace with OpenWeather/WeatherAPI in [llm_engine.py](llm_engine.py) |
| `toggle_smart_lights` | Stub | *"Turn off the living room lights"* | Returns simulated toggle—replace with Home Assistant REST API in [llm_engine.py](llm_engine.py) |

To add a new tool:
1. Define a Python function with clear type hints and a docstring in [llm_engine.py](llm_engine.py).
2. Add it to `self.tools` in `LLMEngine.__init__`.
3. Add keyword matching for it in `LLMEngine.get_relevant_tools`.

---

## Project Structure

```text
jarvis_ai/
├── main.py             # Entry point, CLI args, thread orchestration, SIGINT/SIGTERM & Enter interrupt
├── audio_engine.py     # sounddevice 16kHz mic input, Silero VAD endpointing, barge-in & echo gating
├── stt_engine.py       # faster-whisper async transcription worker
├── llm_engine.py       # Ollama streaming client, 20-msg memory buffer, sentence chunker & tool router
├── tts_engine.py       # Kokoro TTS synthesis worker & sounddevice 24kHz playback stream
├── ui_engine.py        # Draggable 200x200 Tkinter desktop orb with 4 animated states
├── avatar.png          # Orb avatar image asset
├── test_jarvis.py      # Unit tests (unittest) for tools, LLMEngine, and AudioPipeline
├── requirements.txt    # Python dependencies
├── Dockerfile          # Linux container image (python:3.11-slim + PortAudio/ALSA/espeak-ng)
└── .gitignore          # Git ignore rules
```

---

## Docker (Linux)

The included [Dockerfile](Dockerfile) builds a `python:3.11-slim` image with ALSA, PortAudio, and `espeak-ng`:

```bash
# Build the image
docker build -t local-voice-ai .

# Run with host audio device access and host networking (to reach local Ollama on port 11434)
docker run -it \
    --device /dev/snd \
    --network host \
    local-voice-ai
```

> **Note**: Docker Desktop on macOS runs containers inside a Linux VM without direct `/dev/snd` CoreAudio passthrough, so run natively via Python on macOS.

---

## Hardware Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **CPU / GPU** | Quad-core x86_64 or Apple M1 | Apple Silicon M2+ (`MPS`) or NVIDIA GPU (`CUDA`) |
| **RAM** | 8 GB | 16 GB+ |
| **Storage** | 5 GB free | 10 GB+ (for Whisper, Kokoro, and Ollama weights) |
| **Audio** | Built-in mic & speakers | Headset (with `--barge-in headphones`) or directional USB mic |

---

## Troubleshooting

<details>
<summary><b>1. <code>sounddevice</code> / PortAudio fails to install or cannot open microphone</b></summary>

Make sure PortAudio is installed before installing Python packages:
- **macOS**: `brew install portaudio espeak-ng`
- **Ubuntu/Debian**: `sudo apt-get install -y portaudio19-dev alsa-utils libasound2-dev espeak-ng`

On macOS, verify your terminal/IDE has Microphone permission under **System Settings → Privacy & Security → Microphone**.
</details>

<details>
<summary><b>2. <code>ModuleNotFoundError: No module named 'tkinter'</code> on Linux</b></summary>

Install the system Tkinter package for your Python version:
```bash
sudo apt-get install -y python3-tk
```
</details>

<details>
<summary><b>3. Ollama connection refused (<code>127.0.0.1:11434</code>)</b></summary>

Start the Ollama daemon and verify the model is pulled:
```bash
ollama serve
# In another terminal:
ollama list
```
</details>

<details>
<summary><b>4. Kokoro TTS runs on CPU instead of Apple MPS or CUDA</b></summary>

Verify PyTorch sees your GPU:
```bash
python -c "import torch; print('MPS:', torch.backends.mps.is_available(), 'CUDA:', torch.cuda.is_available())"
```
On Apple Silicon, ensure you are using a native `arm64` Python environment rather than Rosetta (`x86_64`).
</details>

<details>
<summary><b>5. Jarvis transcribes its own voice from speakers</b></summary>

- Confirm you are using the default `--barge-in smart` mode (or switch to `--barge-in disabled` if speaker volume is high).
- If wearing headphones, use `--barge-in headphones`.
- You can also interrupt playback instantly by pressing `Enter` in the terminal.
</details>
