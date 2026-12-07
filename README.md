<div align="center">

<img src="avatar.png" width="160" alt="Jarvis Desktop Orb" />

# 🎙️ Jarvis: Real-Time On-Device Voice AI Assistant

### Low-Latency • 100% Local Audio Pipeline • Deterministic Tool Routing

[![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg?style=for-the-badge)](#)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg?style=for-the-badge&logo=python&logoColor=white)](#)
[![STT](https://img.shields.io/badge/STT-faster--whisper%20(base.en)-8A2BE2.svg?style=for-the-badge)](#)
[![LLM](https://img.shields.io/badge/LLM-Ollama%20(Llama%203.2)-FF6F00.svg?style=for-the-badge&logo=ollama&logoColor=white)](#)
[![TTS](https://img.shields.io/badge/TTS-Kokoro%20(af__heart)-FF69B4.svg?style=for-the-badge)](#)
[![Hardware](https://img.shields.io/badge/Hardware-Apple%20MPS%20%7C%20CUDA-blue.svg?style=for-the-badge)](#)
[![Privacy](https://img.shields.io/badge/Privacy-On--Device%20Voice-success.svg?style=for-the-badge)](#)

<p align="center">
  <b>Jarvis</b> is a low-latency, local-first voice assistant designed for natural spoken interaction on consumer hardware.<br>
  Audio capture, Voice Activity Detection (VAD), Speech-to-Text, LLM inference, and Kokoro Text-to-Speech run locally on your machine, paired with deterministic tool routing and an audio-reactive desktop orb widget.
</p>

[Quick Start](#-quick-start-in-3-steps) •
[Architecture](#-system-architecture--concurrency-pipeline) •
[Pipeline Specs](#-subsystem-pipeline--configuration-specs) •
[Core Features](#-core-features--highlights) •
[Tools](#-web--tool-integration) •
[Echo DSP](#-audio-engineering--echo-cancellation) •
[Desktop Orb UI](#-floating-desktop-orb-ui) •
[CLI & Tests](#-cli-usage--configuration-options) •
[Codebase Map](#-codebase-architecture--file-map) •
[Docker](#-docker--container-deployment) •
[Troubleshooting](#-troubleshooting--faq)

---

</div>

## ⚡ Quick Start in 3 Steps

### 1. Install System Audio Dependencies & Python Packages

#### macOS (Homebrew)
```bash
# Install PortAudio and eSpeak NG backends
brew install portaudio espeak-ng

# Install Python dependencies
pip install -r requirements.txt
```

#### Linux (Debian / Ubuntu / Pop!_OS)
```bash
# Install ALSA, PortAudio, and eSpeak NG
sudo apt-get update && sudo apt-get install -y \
    portaudio19-dev \
    alsa-utils \
    libasound2-dev \
    espeak-ng

# Install Python dependencies
pip install -r requirements.txt
```

### 2. Pull the Local Brain (Ollama)
Ensure [Ollama](https://ollama.com/) is installed and running, then pull the Llama 3.2 model:
```bash
ollama pull llama3.2
```

### 3. Launch Jarvis
```bash
python main.py
```

---

## 📐 System Architecture & Concurrency Pipeline

Jarvis coordinates multiple execution threads and non-blocking `asyncio` queues to overlap speech capture, transcription, LLM streaming, and audio synthesis while suppressing speaker echo feedback.

```mermaid
flowchart TB
    subgraph Threads ["Thread Concurrency Isolation"]
        direction TB
        MainThread["🧵 Main GUI Thread\n(Tkinter root loop, Cocoa UI, SIGINT/SIGTERM)"]
        AsyncThread["🧵 Asyncio Event Loop Daemon\n(VAD, STT, LLM & TTS async workers)"]
        ConsoleThread["🧵 Console Key Listener Thread\n(Enter-key manual barge-in trigger)"]
        MicThread["🧵 SoundDevice Input Callback\n(16kHz float32, 32ms / 512-sample chunks)"]
        SpeakerThread["🧵 SoundDevice Output Callback\n(24kHz float32, blocksize=4096 & peak amp)"]
        TTSWorkerThread["🧵 Kokoro Synthesis Worker\n(asyncio.to_thread PyTorch MPS/CUDA/CPU)"]
    end

    subgraph DataPipeline ["Data Stream & Processing Pipeline"]
        MicInput[🎙️ Mic Audio] -->|16kHz float32| MicThread
        MicThread -->|loop.call_soon_threadsafe| RawQueue[(asyncio.Queue\nraw_audio_queue)]
        RawQueue --> VADEngine[⚡ Silero VAD\n(Chunk: 32ms, Prob > 0.5, 0.35s silence)]
        
        VADEngine -->|Speech Buffer >= 0.5s| SpeechQueue[(asyncio.Queue\nspeech_buffer_queue)]
        SpeechQueue --> STTEngine[👂 faster-whisper STT\n(beam_size=1, vad_filter=False, int8/fp16)]
        
        STTEngine -->|Transcribed Text| TextQueue[(asyncio.Queue\ntext_queue)]
        TextQueue --> LLMEngine[🧠 Ollama Llama 3.2\n(temp=0.0, num_ctx=1024, num_predict=50)]
        
        LLMEngine <-->|Keyword Tool Router| Tools[🛠️ Python Tools\n(DuckDuckGo, Yahoo Finance, News RSS, Time)]
        LLMEngine -->|Regex Sentence Chunks| TTSQueue[(asyncio.Queue\ntts_queue)]
        
        TTSQueue --> TTSWorkerThread
        TTSWorkerThread -->|loop.call_soon_threadsafe| PlaybackQueue[(asyncio.Queue\naudio_playback_queue)]
        PlaybackQueue --> SpeakerThread
        SpeakerThread -->|24kHz float32 PCM| SpeakerOutput[📢 Speakers]
        SpeakerThread -.->|Peak Amplitude| UIWidget[🔮 Desktop Orb UI]
        SpeakerThread -.->|Adaptive Echo Lock| VADEngine
    end
```

---

## ⚙️ Subsystem Pipeline & Configuration Specs

Through sentence-level streaming, Kokoro TTS begins synthesizing the first completed sentence while the local LLM is still generating subsequent tokens:

| Pipeline Stage | Engine / Library | Target Device | Key Parameters & Strategy |
| :--- | :--- | :--- | :--- |
| **Microphone Capture** | `sounddevice` / PortAudio | Host CPU | `16kHz` mono `float32`, `32ms` frames (`512` samples) |
| **VAD Endpointing** | `silero-vad` | PyTorch (CPU) | Speech threshold `> 0.5`, `0.35s` silence endpointing & echo cooldown |
| **Speech-to-Text** | `faster-whisper` (`base.en`) | CTranslate2 (CPU `int8` / GPU `float16`) | `beam_size=1`, `vad_filter=False`, skips clips `< 0.5s` |
| **LLM Orchestration** | Ollama (`llama3.2`) | Apple MPS / CUDA / CPU | `temperature=0.0`, `num_ctx=1024`, `num_predict=50`, 20-msg memory cap |
| **Sentence Chunking** | Python `re` stream | Host CPU | Splits at `(?<!\d)[.!?]\s` boundaries; filters raw `{...}` JSON blocks |
| **TTS Synthesis** | Kokoro (`KPipeline`, `af_heart`) | Auto (`cuda` → `mps` → `cpu`) | `lang_code='a'`, `speed=1.1`, sentence-level streaming |
| **Audio Playback** | `sounddevice.OutputStream` | Host CPU | `24kHz` mono `float32`, `blocksize=4096`, peak amplitude tracking |
| **Desktop UI** | Tkinter + `Pillow` | Main GUI Thread | `200x200` borderless transparent orb, `~30 FPS` (`33ms`) animation tick |

---

## 🌟 Core Features & Highlights

- ⚡ **Overlapping Streaming Pipeline**: Sentence-level regex chunking (`(?<!\d)[.!?]\s`), `vad_filter=False` in Whisper, `0.35s` VAD endpointing, and greedy LLM decoding (`temperature=0.0`, `num_predict=50`) keep turn-taking snappy.
- 🔮 **Floating Siri-Style Desktop Orb**: Borderless `200x200` desktop avatar with distinct `IDLE`, `LISTENING`, `THINKING`, and `SPEAKING` ring and scaling animations driven by live playback peak amplitude.
- 🔒 **Local Voice Processing**: Microphone capture, Silero VAD, `faster-whisper` STT, Ollama LLM inference, and Kokoro TTS run completely on-device. External requests occur only when deterministic tool routing invokes web/news/Wikipedia lookups.
- 🔄 **Smart Barge-In Interruption**: Interrupt mid-response by speaking over playback (`smart` or `headphones` mode), immediately halting LLM generation, clearing the playback queue, and filling the output buffer with silence.
- ⌨️ **Console Interruption**: Press `<Enter>` in the terminal at any time to manually trigger `barge_in_event` and cut off playback.
- 🛡️ **Adaptive Echo & Loop Suppression**: Peak-amplitude gating during playback plus a `0.35s` post-playback cooldown prevents speaker audio from triggering self-transcription.
- 🌐 **Deterministic Tool Pre-Filtering**: `get_relevant_tools` inspects user text by keyword before calling Ollama, exposing only the matching tool(s) to reduce tool-calling hallucinations.
- 🍏 **Hardware Acceleration**: Kokoro TTS automatically selects `cuda` if available, then Apple Silicon `mps`, falling back to `cpu`.

---

## 🌐 Web & Tool Integration

`llm_engine.py` deterministically filters and exposes Python tools based on query keywords before prompting Ollama:

| Capability | Example Query | Tool Function | Implementation / Provider |
| :--- | :--- | :--- | :--- |
| **📈 Stock Quotes** | *"What is Tesla's stock price today?"* | `search_web` | Yahoo Finance chart API (`TSLA`, `AAPL`, `MSFT`, `GOOGL`, `AMZN`, `NVDA`, `META`, `NFLX`, `AMD`, `INTC`) + DuckDuckGo |
| **🌐 Web Search** | *"Who won the Formula 1 race yesterday?"* | `search_web` | DuckDuckGo (`duckduckgo_search.DDGS`) |
| **🏛️ Leaders & Facts** | *"Who is the prime minister of the UK?"* | `search_web` | DuckDuckGo Search (triggered by political & question keywords) |
| **📰 Breaking News** | *"What happened today in breaking news?"* | `get_latest_news` | Google News RSS feed (top 4 headlines) |
| **⏰ System Clock** | *"What time is it?"* | `get_current_time` | Local system clock (`%I:%M %p`) |
| **📚 Encyclopedia** | — *(registered tool)* | `search_wikipedia` | Wikipedia Search & REST Summary API |
| **☀️ Weather** | *"What's the weather in Tokyo?"* | `get_weather` | Local stub (returns simulated conditions; ready for OpenWeather API) |
| **💡 Smart Lights** | *"Turn off the living room lights"* | `toggle_smart_lights` | Local stub (returns simulated toggle; ready for Home Assistant REST API) |

---

## 🎛️ Audio Engineering & Echo Cancellation

### Dynamic Acoustic Lock Formula
To prevent speaker output from looping back into the microphone in `smart` mode without requiring hardware AEC, `audio_engine.py` compares the incoming chunk's peak amplitude $A_{\text{mic}} = \max(|x_{\text{mic}}|)$ against the active speaker chunk's peak amplitude $A_{\text{speaker}} = \max(|x_{\text{speaker}}|)$:

$$\text{Lock}_{\text{mic}} = A_{\text{mic}} < \max\left(0.08,\; 1.5 \times A_{\text{speaker}}\right)$$

* **Feedback & Cooldown Suppression**: When Jarvis is speaking and $A_{\text{mic}}$ stays below the threshold, incoming frames are discarded. After playback ends, a `0.35s` cooldown suppresses trailing room reverb (skipped in `headphones` mode).
* **Smart Barge-In**: When the user speaks loudly enough that $A_{\text{mic}} \ge \max(0.08,\; 1.5 \times A_{\text{speaker}})$, Silero VAD evaluates the chunk and triggers `barge_in_event` upon speech onset (`speech_prob > 0.5`).

### Barge-In Modes
```bash
# Smart Mode (Default: peak-amplitude-gated interrupt + 0.35s cooldown)
python main.py --barge-in smart

# Headphones Mode (Full-duplex open mic; no echo lock or cooldown)
python main.py --barge-in headphones

# Disabled Mode (Half-duplex mic lock while TTS is playing)
python main.py --barge-in disabled
```

---

## 🔮 Floating Desktop Orb UI

The desktop widget in `ui_engine.py` runs on the main thread (centered above the macOS Dock) and updates at ~30 FPS (`33ms`) across four visual states:

| State | Glowing Ring Colors | Avatar Animation Behavior |
| :--- | :--- | :--- |
| **IDLE** | White (`#ffffff`) | Gentle `2%` breathing scale oscillation |
| **LISTENING** | Concentric Cyan / Blue (`#00f0ff`, `#00a8ff`) | Calm vertical bobbing and `3%` breathing scale |
| **THINKING** | Shifting Purple / Magenta (`#bd00ff`, `#bf57ff`) | Orbital ring shift with gentle horizontal/vertical sway |
| **SPEAKING** | Dynamic Green / Teal (`#00ff66`, `#00ffcc`) | Vertical bobbing, horizontal wiggle, and `0.9x–1.3x` scaling driven by TTS peak amplitude |

### macOS Cocoa Transparency & GC Retention
Standard transparent Tkinter windows (`bg='systemTransparent'`) on macOS can produce alpha compositing artifacts around semi-transparent PNG edges. `ui_engine.py` renders a dynamically sized solid white circle (`#ffffff`) behind `avatar.png` and binds `self.canvas.image = self.avatar_img` to prevent Tkinter garbage collection sweeps from clearing frames. Click and drag anywhere on the orb to reposition it.

---

## 🚀 CLI Usage & Configuration Options

### Launch Modes
```bash
# Smart Mode (Default - peak-amplitude-gated barge-in for speakers)
python main.py

# Headphones Mode (Recommended for headsets - full-duplex open mic)
python main.py --barge-in headphones

# Disabled Mode (Half-duplex mic lock during speech output)
python main.py --barge-in disabled
```

### Custom STT Model Selection
Select any `faster-whisper` model size (default `base.en`, e.g. `tiny.en`, `base.en`, `small.en`, `medium.en`):
```bash
python main.py --stt-model small.en
```

### Standalone Desktop Widget Testing
Cycle through `IDLE`, `LISTENING`, `THINKING`, and `SPEAKING` animations independently:
```bash
python ui_engine.py
```

### Automated Unit Test Suite
Run the 10-test suite covering tool functions, deterministic setup, memory pruning, and audio pipeline initialization:
```bash
python -m unittest test_jarvis.py
```

---

## 📁 Codebase Architecture & File Map

| File | Purpose | Subsystem Layer |
| :--- | :--- | :--- |
| [main.py](main.py) | Entry point, CLI flags, thread coordination, console `<Enter>` interrupt, signal handling | Core Orchestrator |
| [audio_engine.py](audio_engine.py) | `sounddevice` 16kHz mic capture, Silero VAD endpointing, and adaptive echo gating | DSP & Audio In |
| [stt_engine.py](stt_engine.py) | Async Speech-to-Text transcription powered by `faster-whisper` | Speech Recognition |
| [llm_engine.py](llm_engine.py) | Ollama `llama3.2` async streaming, 20-message memory buffer, and keyword tool router | Language & Reasoning |
| [tts_engine.py](tts_engine.py) | Kokoro TTS (`af_heart`) synthesis and `sounddevice` 24kHz playback worker | Voice Synthesis |
| [ui_engine.py](ui_engine.py) | Floating `200x200` Tkinter desktop orb widget with 4 animated states | User Interface |
| [avatar.png](avatar.png) | Desktop orb graphical asset scaled dynamically via `Pillow` | UI Asset |
| [test_jarvis.py](test_jarvis.py) | Unit test suite (`unittest`) for tools, `LLMEngine`, and `AudioPipeline` | Verification |
| [Dockerfile](Dockerfile) | `python:3.11-slim` Linux container setup with ALSA, PortAudio, and `espeak-ng` | Deployment |
| [requirements.txt](requirements.txt) | Python package dependencies | Environment |
| [.gitignore](.gitignore) | Git ignore patterns for Python bytecode, virtual environments, and OS files | Project Hygiene |

---

## 🐳 Docker & Container Deployment

To build and run Jarvis inside a Linux container (`python:3.11-slim`) with host ALSA audio passthrough:

```bash
# Build the Docker image
docker build -t local-voice-ai .

# Run container with ALSA audio device and host networking (for local Ollama)
docker run -it \
    --device /dev/snd \
    --network host \
    local-voice-ai
```

---

## 💻 Hardware Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Processor** | Quad-core x86_64 or Apple Silicon M1 | Apple Silicon M2/M3/M4 or NVIDIA RTX 3060+ |
| **RAM** | 8 GB | 16 GB+ (Apple Silicon or NVIDIA GPU) |
| **Storage** | 5 GB available | 10 GB (for Whisper & Ollama models) |
| **Microphone** | Built-in mic | Dedicated directional USB mic or headset |
| **OS** | macOS 12+ / Linux | macOS 14+ (Apple Silicon M-series recommended) |

---

## 🛠️ Troubleshooting & FAQ

<details>
<summary><b>1. PortAudio or sounddevice installation on macOS / Linux</b></summary>
<br>

Ensure system audio headers are installed:
- **macOS**: `brew install portaudio espeak-ng`
- **Linux**: `sudo apt-get install -y portaudio19-dev alsa-utils libasound2-dev espeak-ng`

Then install Python packages:
```bash
pip install -r requirements.txt
```
</details>

<details>
<summary><b>2. Ollama connection refused (127.0.0.1:11434)</b></summary>
<br>

Make sure the Ollama daemon is running in the background:
```bash
ollama serve
# In another terminal verify:
ollama list
```
</details>

<details>
<summary><b>3. Kokoro TTS fallback to CPU instead of MPS/CUDA</b></summary>
<br>

Verify PyTorch detects your GPU accelerator:
```python
import torch
print("MPS Available:", torch.backends.mps.is_available())
print("CUDA Available:", torch.cuda.is_available())
```
If MPS is not detected on Apple Silicon, ensure you installed PyTorch via native `arm64` Python.
</details>

<details>
<summary><b>4. Microphone self-transcription during speaker playback</b></summary>
<br>

Use `smart` barge-in mode (default) for speakers or `headphones` mode when wearing a headset:
```bash
python main.py --barge-in smart
```
You can also press `<Enter>` in the terminal to immediately cut off speech playback.
</details>
