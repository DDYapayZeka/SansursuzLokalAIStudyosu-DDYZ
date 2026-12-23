[Türkçe](README.md) · **English** · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Sansürsüz Lokal AI Stüdyosu - DD:YZ

<p align="center">
  <img src="logo.png" alt="Sansürsüz Lokal AI Stüdyosu - DD:YZ logo" width="180" />
</p>

<p align="center">
  <strong>A fully portable, 100% local AI studio for Windows, Linux and macOS that needs no separate installation: Stable Diffusion (image generation), LLMs (AI chat), Whisper (speech to text) and Kokoro (text to speech). Runs with NVIDIA/AMD/Intel GPU and Apple Silicon acceleration.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge&logo=offline" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://youtu.be/iykgwvycFio">📺 Watch the setup and intro video (DD:YZ channel, in Turkish)</a>
</p>

> ℹ️ The app's interface is in Turkish. Menu names below are given in Turkish with their meaning in brackets.

> [!IMPORTANT]
> ### ⚠️ Quick update for earlier downloads (25 October 2026)
> **If you downloaded the project after 25 October 2026, ignore this section; you already have the latest patched version.**
>
> If you downloaded it **before 25 October 2026**, follow these **3 easy steps** to get the published Node.js (CVE-2026-111497, CVE-2026-105482 etc.) and server security patches *(your downloaded AI models and outputs are not deleted)*:
>
> 1. **Update the files:** run `git pull`, or download the new code from GitHub and copy it over your existing folder.
> 2. **Delete the old Node.js folder:**
>    * **Windows:** delete the `app/tools/node-win` folder.
>    * **Linux:** delete the `app/tools/node-linux` folder.
>    * **macOS:** delete the `app/tools/node-mac` folder.
> 3. **Start the project:** run `windows.bat` (or `linux.sh` / `mac.sh`). It notices the missing folder and downloads the patched **Node.js v22.23.4 LTS** automatically.

---

## 📑 Contents

* [What is Sansürsüz Lokal AI Stüdyosu?](#nedir)
* [Key features](#ozellikler)
* [Security and update notice (25 October 2026)](#guvenlik)
* [Workspaces and engine architecture](#mimari)
* [Supported models](#modeller)
* [Folder structure](#yapi)
* [Getting started (setup and launch)](#baslarken)
  * [Windows setup](#windows-kurulumu)
  * [Linux setup](#linux-kurulumu)
  * [macOS setup](#macos-kurulumu)
* [Hardware compatibility and acceleration](#donanim)
* [Troubleshooting and FAQ](#sss)
* [Building from source (advanced)](#derleme)
* [Licence](#lisans)
* [Credits](#tesekkur)
* [Contact and community](#iletisim)

---

## <a id="nedir"></a> 💡 What is Sansürsüz Lokal AI Stüdyosu?

**Sansürsüz Lokal AI Stüdyosu - DD:YZ** (Turkish for "Uncensored Local AI Studio") is a fully offline, portable, *self-contained* all-in-one local AI hub for Windows, Linux and macOS. Unlike cloud services, it runs entirely on your own hardware, with no censorship, content filtering, tracking, subscription fees or mandatory login.

It brings four main local AI capabilities together in one easy desktop interface:

1. 🎨 **Image generation (Stable Diffusion):** create and edit high-quality, uncensored images offline with `.safetensors`, `.gguf` or `.ckpt` model weights.
2. 💬 **Text chat (LLMs):** chat privately and without limits with open source language models (GGUF format), powered by the official high-performance `llama.cpp`.
3. 🎙️ **Speech to text (Whisper STT):** turn recordings, microphone input and conversations into text with the built-in `whisper.cpp` engine.
4. 🔊 **Text to speech (Kokoro TTS):** have the AI's text answers read aloud offline in a natural voice with the `Kokoro-82M` ONNX model.

---

## <a id="ozellikler"></a> ✨ Key features

* 🔒 **100% offline and private:** all AI inference happens on your local hardware. No internet connection, telemetry, cloud logging or API key is needed.
* 📦 **No installation hassle (portable):** no need to install Node.js, Python or complex packages system-wide. The project lives in one independent folder and can even run from a USB stick.
* ⚡ **Automatic hardware acceleration:** detects your system and enables NVIDIA (CUDA), AMD (ROCm / Vulkan), Intel (Vulkan / OpenVINO NPU) or Apple Silicon (Metal) acceleration.
* 📥 **Built-in model manager:** download and manage open models from Hugging Face with one click, inside the app.
* 📊 **Live performance monitor:** watch CPU, RAM, GPU and VRAM usage live in the web interface.
* 🖼️ **Local output gallery:** keeps every generated image, its prompt parameters and JSON metadata in an organised gallery.

---

## <a id="guvenlik"></a> 🛡️ Security and update notice (25 October 2026)

On 25 October 2026 the project was reviewed against the security bulletins published between 21 and 25 October. The portable Node.js was raised to `v22.23.4 LTS` and `vite` to `^8.3.3`, the local server was limited to `127.0.0.1` and protected against path traversal, and the web search module was hardened against SSRF. The PHP vulnerabilities announced in the same week do not affect the project, because it contains no PHP. The full report is in the [Turkish README](README.md#guvenlik).

---

## <a id="mimari"></a> 🏗️ Workspaces and engine architecture

To avoid wasting system RAM or graphics memory (VRAM), the text and image engines exclude each other by default. You can switch between workspaces with one click in the interface:

* **Image generation workspace:** uses the optimised `stable-diffusion.cpp` engine. Downloaded image models are stored in `app/models/`.
* **Text chat workspace:** uses the portable `llama.cpp` server engine. Language models (`.gguf`) are stored in `app/llm-models/`.
* **Speech recognition (Whisper):** uses the `whisper.cpp` engine to process microphone input or audio files (`app/speech-models/`).
* **Spoken answers (Kokoro TTS):** uses the `kokoro-js` runtime to turn text into natural speech (`app/tts-models/`).

---

## <a id="modeller"></a> 🧠 Supported models

The app is optimised for single-file local models that the built-in engines can load directly.

### Image generation models

| Model type | Support | File location | Notes |
| :--- | :--- | :--- | :--- |
| **Stable Diffusion 1.5 Checkpoint** | ✅ Full support | `app/models/` | Best speed and compatibility. Uses `.safetensors` or `.ckpt` files. |
| **SDXL Checkpoint** | ✅ Full support | `app/models/` | High resolution and quality. Needs more VRAM than SD 1.5. |
| **Single-file SD/SDXL GGUF** | ⚠️ Limited | `app/models/` | Only GGUF checkpoints packed as one standalone file are supported. |
| **OpenVINO image models** | ⚡ Intel NPU | `app/openvino-models/` | Can be downloaded from the Model Yöneticisi (Model Manager) after the Intel Core Ultra NPU setup. |
| **CoreML image models** | 🍎 Apple Silicon | `app/models/` | Runs on macOS with Apple Silicon and CoreML optimisation. |
| **Multi-file Flux, Hunyuan, Wan, Z-Image** | ❌ Not supported | - | Complex workflows that need separate diffusion, VAE and text-encoder files cannot be loaded with one click. |
| **LoRA / ControlNet / standalone VAE** | ❌ Not supported | - | Helper components cannot be started as independent models. |

#### Some image models recommended in the Model Manager:

| Model name | File name | Architecture | Size | Recommended use |
| :--- | :--- | :--- | :--- | :--- |
| **Juggernaut XL v9 Lightning** | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | High-quality photorealistic portraits and landscapes (fast, 4-8 steps). |
| **DreamShaper XL Lightning** | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | Illustration, digital art, fantasy and 3D render style output. |
| **DreamShaper 8** | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | Fast, low-memory general-purpose generation for entry-level and mid-range GPUs. |
| **CyberRealistic V8** | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | Lightweight SD 1.5 model for realistic people and environment details. |
| **Rev Animated** | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | Anime, stylised drawing and animation-style images. |

---

### Text, speech and voice models

| Workspace | Supported formats | File location | Notes |
| :--- | :--- | :--- | :--- |
| **Text chat (LLM)** | `.gguf` (llama.cpp) | `app/llm-models/` | All open language models in GGUF format: Qwen 2.5, Llama 3, Mistral, Gemma and more. A matching `mmproj` file can be added for vision. |
| **Speech to text (STT)** | whisper.cpp `.bin` | `app/speech-models/` | Whisper models in GGML format (`base`, `small`, `medium` etc.). |
| **Text to speech (TTS)** | Kokoro `.json` and weights | `app/tts-models/` | Natural speech with the built-in Kokoro runtime. It has no Turkish voice. |

---

## <a id="yapi"></a> 📁 Folder structure

```text
SansursuzLokalAIStudyosu-DDYZ/
├── windows.bat                # Windows launcher (double-click to open)
├── linux.sh                   # Linux launcher (run from the terminal)
├── mac.sh                     # macOS launcher (run from the terminal)
├── LICENSE                    # MIT open source licence
├── README.md                  # Detailed documentation in Turkish
├── scripts/
│   ├── setup/                 # Automatic setup scripts for each platform
│   ├── reset/                 # Clean setup and environment reset tools
│   ├── server/                # Node.js local web server and process manager
│   └── build/                 # Optional helpers for building from source
└── app/
    ├── frontend/              # Web interface source code (React + Vite)
    ├── models/                # Image models (.safetensors, .ckpt)
    ├── llm-models/            # Language models (.gguf)
    ├── speech-models/         # Whisper speech models (.bin)
    ├── tts-models/            # Kokoro voice models
    └── outputs/               # Generated images and their parameters
```

---

## <a id="baslarken"></a> 🚀 Getting started (setup and launch)

Make sure a modern web browser (Chrome, Edge, Brave, Firefox etc.) is installed, then follow the steps for your operating system:

### <a id="windows-kurulumu"></a> 🪟 Windows setup

1. **Start:** double-click `windows.bat`.
   > *On first run the script downloads and configures the portable Node.js environment and the right GPU/CPU engines for your system.*
2. **Add models:** drop your downloaded models into the matching folders, or download them with one click from the **Model Yöneticisi** (Model Manager) tab.
3. **Start using it:** `http://localhost:1420` opens in your browser automatically.

---

### <a id="linux-kurulumu"></a> 🐧 Linux setup

#### 1. Standard terminal setup and launch
To install from the terminal on Ubuntu, Debian, Fedora, Arch, Linux Mint and similar distributions:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
   cd SansursuzLokalAIStudyosu-DDYZ
   ```

2. **Make the scripts executable:**
   ```bash
   chmod +x linux.sh scripts/setup/*.sh
   ```

3. **Start the app:**
   ```bash
   ./linux.sh
   ```
   > [!NOTE]
   > **First run:** the script installs the portable Linux Node.js environment and the GPU/CPU engines under `app/` and opens your browser.
   > - **NVIDIA users:** CUDA acceleration is detected or installed automatically.
   > - **AMD Radeon GPU:** run `./linux.sh --max-perf` to add ROCm support.
   > - **Intel Core Ultra NPU:** use `./linux.sh --setup-openvino` for OpenVINO NPU support.

4. **Add models:** download models with one click from the **Model Yöneticisi** (Model Manager) tab, or move your own models into `app/models/` or `app/llm-models/`.

#### 2. Setup on a USB stick / external drive (portable use)
The project is **100% self-contained**; it installs no global packages on your operating system. All engines, settings and downloaded models stay inside the project's own folder (`app/`), so you can run the studio plug-and-play from a USB stick or an external SSD.

* **⚠️ USB file system format (important):**
  * **Do not use FAT32:** FAT32 does not support single files **larger than 4 GB**. AI models are usually 4-8 GB or more, so the download would stop halfway.
  * **Recommended formats:** **exFAT** or **NTFS** for shared use on Windows and Linux, **ext4** if you only use Linux (USB 3.0+ or an external SSD is recommended).

* **Running from USB, step by step:**
  1. Plug in the USB stick and go to its folder in the terminal:
     ```bash
     cd /media/$USER/USB_DISKINIZIN_ADI/
     ```
  2. Clone the project directly onto the USB stick:
     ```bash
     git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
     cd SansursuzLokalAIStudyosu-DDYZ
     ```
  3. Start it:
     ```bash
     bash linux.sh
     ```
     > [!TIP]
     > **If you get a permission error:** some Linux distributions mount external USB drives with the `noexec` flag for security. If `./linux.sh` is refused, start it with `bash linux.sh`.

---

### <a id="macos-kurulumu"></a> 🍏 macOS setup

1. **Make the script executable:** open the terminal and run this in the project folder:
   ```bash
   chmod +x mac.sh
   ```
2. **Start:**
   ```bash
   ./mac.sh
   ```
   > The prebuilt macOS engine is optimised for **Apple Silicon (M1, M2, M3, M4 or newer)** and uses **Metal** GPU acceleration.
3. **Start using it:** open `http://localhost:1420` in your browser.

---

## <a id="donanim"></a> 🖥️ Hardware compatibility and acceleration

### Windows hardware support

| Graphics card / hardware | Technology used | Acceleration | Notes |
| :--- | :--- | :--- | :--- |
| **NVIDIA RTX / GTX** | CUDA | 🟢 Native hardware | Best performance with CUDA 12 optimisations (`sd-cuda.exe`). |
| **AMD Radeon** | Vulkan | 🟢 Native hardware | High performance with Vulkan API acceleration (`sd-vulkan.exe`). |
| **Intel Arc / Iris Xe** | Vulkan | 🟢 Native hardware | Vulkan acceleration is used for Intel GPUs. |
| **Integrated graphics / CPU only** | CPU | 🟡 CPU mode | Runs on the CPU cores without hardware acceleration (slower). |

### Linux hardware support

| Graphics card / hardware | Primary engine | Fallback engine | Notes |
| :--- | :--- | :--- | :--- |
| **NVIDIA** | CUDA / Vulkan | Vulkan / CPU | NVIDIA cards are detected automatically. Installs the prebuilt CUDA binary or builds it from source. |
| **AMD Radeon** | ROCm | Vulkan | Gives the best AMD performance if the ROCm drivers are installed. |
| **Intel Arc / integrated** | Vulkan | CPU | Multi-vendor Vulkan API support. |
| **Intel Core Ultra NPU** | OpenVINO NPU | CPU | Requires the Intel Linux NPU driver, kernel 6.6+ and `./linux.sh --setup-openvino`. |
| **CPU only** | CPU | - | Runs on the processor on every system. |

### macOS hardware support

| Hardware architecture | Primary acceleration | Notes |
| :--- | :--- | :--- |
| **Apple Silicon (M1 - M4)** | Metal GPU / Neural Engine | Excellent memory and GPU efficiency with the official ARM64 engine. |

---

## <a id="sss"></a> ❓ Troubleshooting and FAQ

* **Resetting and repairing the environment:**  
  If a component was not downloaded completely or you want a clean environment, run `scripts/reset/reset.ps1` (Windows) or `scripts/reset/reset.sh` (Linux/macOS). This does **not** delete your models or generated images; it only renews the engines and the cache.

* **Linux `GLIBC_2.38 not found` error:**  
  The prebuilt Linux engines need the modern `glibc 2.38+` libraries (Ubuntu 24.04, Fedora 40+, Mint 22 etc.). On an older distribution, upgrade your operating system or build the engines from source.

* **Port conflict (port in use warning):**  
  The web interface uses port `1420` by default. If it is taken, the app finds the next free port and starts there.

* **Choosing between two GPUs / integrated graphics on Linux:**  
  On Linux laptops with two graphics cards, start the app like this to force the Vulkan engine to use the discrete card:  
  `SD_VULKAN_DEVICE=vulkan1 ./linux.sh`

* **Windows `0xC0000135` (missing DLL) error:**  
  Your system is missing the required graphics driver or the Vulkan/CUDA runtime. Update your graphics driver (NVIDIA Game Ready / AMD Adrenalin).

---

## <a id="derleme"></a> 🛠️ Building from source (advanced)

If you use an older Linux distribution or special hardware, you can build the backend engines from scratch on your own system:

### Requirements
* `git`, `cmake`, `make` (or `ninja`) and a modern C++17 compiler (`g++` / `clang++`).
* **For CUDA:** NVIDIA CUDA Toolkit (`nvcc`).
* **For Vulkan:** the Vulkan SDK and the `glslc` package.

### Build steps:
```bash
# 1. Clone the source repository
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. Configure for your hardware (choose one):
# CUDA (NVIDIA):
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan (AMD / Intel):
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal:
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. Start the build
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. Copy the resulting binaries into the matching project folder
cp bin/sd* /yol/SansursuzLokalAIStudyosu-DDYZ/app/backend/linux/vulkan/sd-vulkan
```

---

## <a id="lisans"></a> 📜 Licence

This project is released under the **[MIT License](LICENSE)**. The `stable-diffusion.cpp` and `llama.cpp` projects it uses have their own open source licences (MIT). The AI models you download are subject to their own terms of use.

---

## <a id="tesekkur"></a> 🤝 Credits

This project is a refactored version of the original **[Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)** by [techjarves](https://github.com/techjarves), translated into Turkish and extended with new features. We thank **techjarves** for this valuable contribution to the open source world.

* **Original project:** [techjarves/Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)
* **This version:** adds a Turkish interface, model download optimisations, better one-click model management and support for more platforms.

---

## <a id="iletisim"></a> 📢 Contact and community

* 📺 **Our YouTube channel:** [Derine Dalıyoruz: Yapay Zeka (DD:YZ)](https://www.youtube.com/@derinedaliyoruzyapayzeka)
* 📧 **Email:** [divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)

If you like the project, you can support it with a **⭐ star** on GitHub and by subscribing to our YouTube channel!
