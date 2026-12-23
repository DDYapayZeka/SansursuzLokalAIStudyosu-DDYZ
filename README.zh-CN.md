[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · **简体中文** · [繁體中文](README.zh-TW.md)

# Sansürsüz Lokal AI Stüdyosu - DD:YZ

<p align="center">
  <img src="logo.png" alt="Sansürsüz Lokal AI Stüdyosu - DD:YZ logo" width="180" />
</p>

<p align="center">
  <strong>适用于 Windows、Linux 和 macOS 的完全便携、100% 本地运行的 AI 工作室，无需另行安装：Stable Diffusion（图像生成）、LLM（AI 聊天）、Whisper（语音转文字）和 Kokoro（文字转语音）。支持 NVIDIA/AMD/Intel GPU 和 Apple Silicon 加速。</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge&logo=offline" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://youtu.be/iykgwvycFio">📺 观看安装与介绍视频（DD:YZ 频道，土耳其语）</a>
</p>

> ℹ️ 应用界面为土耳其语。下文中的菜单名称保留土耳其语原文，括号内为中文含义。

> [!IMPORTANT]
> ### ⚠️ 早期下载用户的快速更新步骤（2026 年 10 月 25 日）
> **如果您在 2026 年 10 月 25 日之后下载了本项目，请忽略此部分；您使用的已经是最新的修补版本。**
>
> 如果您在 **2026 年 10 月 25 日之前**下载，只需完成以下 **3 个简单步骤**，即可获得已发布的 Node.js（CVE-2026-111497、CVE-2026-105482 等）和服务器安全补丁 *（您下载的 AI 模型和生成结果不会被删除）*：
>
> 1. **更新文件：** 运行 `git pull`，或从 GitHub 下载新代码并覆盖到现有文件夹。
> 2. **删除旧的 Node.js 文件夹：**
>    * **Windows：** 删除 `app/tools/node-win` 文件夹。
>    * **Linux：** 删除 `app/tools/node-linux` 文件夹。
>    * **macOS：** 删除 `app/tools/node-mac` 文件夹。
> 3. **启动项目：** 运行 `windows.bat`（或 `linux.sh` / `mac.sh`）。系统会检测到缺失的文件夹，并自动下载已修补的 **Node.js v22.23.4 LTS**。

---

## 📑 目录

* [Sansürsüz Lokal AI Stüdyosu 是什么？](#nedir)
* [主要特点](#ozellikler)
* [安全与更新公告（2026 年 10 月 25 日）](#guvenlik)
* [工作区与引擎架构](#mimari)
* [支持的模型](#modeller)
* [文件夹结构](#yapi)
* [快速开始（安装与运行）](#baslarken)
  * [Windows 安装](#windows-kurulumu)
  * [Linux 安装](#linux-kurulumu)
  * [macOS 安装](#macos-kurulumu)
* [硬件兼容性与加速](#donanim)
* [故障排除与常见问题](#sss)
* [从源码编译（高级）](#derleme)
* [许可证](#lisans)
* [致谢](#tesekkur)
* [联系与社区](#iletisim)

---

## <a id="nedir"></a> 💡 Sansürsüz Lokal AI Stüdyosu 是什么？

**Sansürsüz Lokal AI Stüdyosu - DD:YZ**（土耳其语，意为“无审查本地 AI 工作室”）是面向 Windows、Linux 和 macOS 的一体化本地 AI 中心，完全离线、便携、自成一体（*self-contained*）。与云端服务不同，它完全在您自己的硬件上运行，没有审查、内容过滤、数据追踪、订阅费用，也不强制登录。

它把四项主要的本地 AI 功能集中在一个简单易用的桌面界面中：

1. 🎨 **图像生成（Stable Diffusion）：** 使用 `.safetensors`、`.gguf` 或 `.ckpt` 模型离线生成和编辑高质量、无审查的图像。
2. 💬 **文字聊天（LLM）：** 借助官方高性能的 `llama.cpp`，用开源语言模型（GGUF 格式）进行完全私密、不受限制的聊天。
3. 🎙️ **语音转文字（Whisper STT）：** 用内置的 `whisper.cpp` 引擎把录音、麦克风输入和对话转换为文字。
4. 🔊 **文字转语音（Kokoro TTS）：** 使用 `Kokoro-82M` ONNX 模型，离线以自然的声音朗读 AI 的文字回答。

---

## <a id="ozellikler"></a> ✨ 主要特点

* 🔒 **100% 离线且私密：** 所有 AI 推理都在本地硬件上完成。无需联网、遥测、云端日志或 API 密钥。
* 📦 **免安装烦恼（便携）：** 无需在系统中安装 Node.js、Python 或复杂的软件包。项目位于一个独立文件夹中，甚至可以从 U 盘运行。
* ⚡ **自动硬件加速：** 自动检测系统，并启用 NVIDIA（CUDA）、AMD（ROCm / Vulkan）、Intel（Vulkan / OpenVINO NPU）或 Apple Silicon（Metal）加速。
* 📥 **内置模型管理器：** 在应用内一键下载并管理 Hugging Face 上的开放模型。
* 📊 **实时性能监控：** 在网页界面中实时查看 CPU、RAM、GPU 和 VRAM 的使用情况。
* 🖼️ **本地作品库：** 自动整理并保存所有生成的图像、提示词参数和 JSON 元数据。

---

## <a id="guvenlik"></a> 🛡️ 安全与更新公告（2026 年 10 月 25 日）

2026 年 10 月 25 日，项目依据 10 月 21 日至 25 日发布的安全公告完成了检查。便携版 Node.js 升级到 `v22.23.4 LTS`，`vite` 升级到 `^8.3.3`；本地服务器仅监听 `127.0.0.1`，并加入路径遍历防护；网页搜索模块加强了 SSRF 防护。同一周公布的 PHP 漏洞不影响本项目，因为项目中没有 PHP。完整报告见[土耳其语 README](README.md#guvenlik)。

---

## <a id="mimari"></a> 🏗️ 工作区与引擎架构

为避免浪费内存（RAM）和显存（VRAM），文字引擎与图像引擎默认互斥运行。您可以在界面中一键切换工作区：

* **图像生成工作区：** 使用经过优化的 `stable-diffusion.cpp` 引擎。图像模型存放在 `app/models/`。
* **文字聊天工作区：** 使用便携式 `llama.cpp` 服务器引擎。语言模型（`.gguf`）存放在 `app/llm-models/`。
* **语音识别（Whisper）：** 使用 `whisper.cpp` 引擎处理麦克风或音频文件（`app/speech-models/`）。
* **语音回答（Kokoro TTS）：** 使用 `kokoro-js` 运行环境把文字转换为自然的语音（`app/tts-models/`）。

---

## <a id="modeller"></a> 🧠 支持的模型

本应用针对可由内置引擎直接加载的单文件本地模型进行了优化。

### 图像生成模型

| 模型类型 | 支持情况 | 文件位置 | 说明 |
| :--- | :--- | :--- | :--- |
| **Stable Diffusion 1.5 Checkpoint** | ✅ 完全支持 | `app/models/` | 速度最快、兼容性最好。使用 `.safetensors` 或 `.ckpt` 文件。 |
| **SDXL Checkpoint** | ✅ 完全支持 | `app/models/` | 高分辨率、高质量。比 SD 1.5 需要更多显存。 |
| **单文件 SD/SDXL GGUF** | ⚠️ 有限支持 | `app/models/` | 仅支持打包为独立单文件的 GGUF checkpoint。 |
| **OpenVINO 图像模型** | ⚡ Intel NPU | `app/openvino-models/` | 完成 Intel Core Ultra NPU 设置后，可在 Model Yöneticisi（模型管理器）中下载。 |
| **CoreML 图像模型** | 🍎 Apple Silicon | `app/models/` | 在 macOS 上借助 Apple Silicon 和 CoreML 优化运行。 |
| **多文件的 Flux、Hunyuan、Wan、Z-Image** | ❌ 不支持 | - | 需要单独的扩散、VAE 和 text-encoder 文件的复杂工作流无法一键加载。 |
| **LoRA / ControlNet / 单独的 VAE** | ❌ 不支持 | - | 辅助组件不能作为独立模型启动。 |

#### 模型管理器中推荐的部分图像模型：

| 模型名称 | 文件名 | 架构 | 大小 | 推荐用途 |
| :--- | :--- | :--- | :--- | :--- |
| **Juggernaut XL v9 Lightning** | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | 高质量的照片级写实人像和风景（快速，4-8 步）。 |
| **DreamShaper XL Lightning** | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | 插画、数字艺术、奇幻和 3D 渲染风格作品。 |
| **DreamShaper 8** | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | 快速、低显存占用的通用生成，适合入门和中端 GPU。 |
| **CyberRealistic V8** | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | 轻量级 SD 1.5 模型，适合写实的人物和环境细节。 |
| **Rev Animated** | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | 动漫、风格化绘画和动画风格的图像。 |

---

### 文字、语音识别与语音合成模型

| 工作区 | 支持的格式 | 文件位置 | 说明 |
| :--- | :--- | :--- | :--- |
| **文字聊天（LLM）** | `.gguf` (llama.cpp) | `app/llm-models/` | 所有 GGUF 格式的开放语言模型：Qwen 2.5、Llama 3、Mistral、Gemma 等。如需图像理解（Vision），可添加匹配的 `mmproj` 文件。 |
| **语音转文字（STT）** | whisper.cpp `.bin` | `app/speech-models/` | GGML 格式的 Whisper 模型（`base`、`small`、`medium` 等）。 |
| **文字转语音（TTS）** | Kokoro `.json` 与权重 | `app/tts-models/` | 内置 Kokoro 运行环境，声音自然。没有土耳其语声音。 |

---

## <a id="yapi"></a> 📁 文件夹结构

```text
SansursuzLokalAIStudyosu-DDYZ/
├── windows.bat                # Windows 启动器（双击打开）
├── linux.sh                   # Linux 启动器（在终端中运行）
├── mac.sh                     # macOS 启动器（在终端中运行）
├── LICENSE                    # MIT 开源许可证
├── README.md                  # 详细的土耳其语文档
├── scripts/
│   ├── setup/                 # 各平台的自动安装脚本
│   ├── reset/                 # 全新安装与环境重置工具
│   ├── server/                # Node.js 本地网页服务器与进程管理
│   └── build/                 # 可选的源码编译辅助工具
└── app/
    ├── frontend/              # 网页界面源代码（React + Vite）
    ├── models/                # 图像模型（.safetensors, .ckpt）
    ├── llm-models/            # 语言模型（.gguf）
    ├── speech-models/         # Whisper 语音模型（.bin）
    ├── tts-models/            # Kokoro 语音合成模型
    └── outputs/               # 生成的图像及其参数
```

---

## <a id="baslarken"></a> 🚀 快速开始（安装与运行）

请先确认已安装现代浏览器（Chrome、Edge、Brave、Firefox 等），然后按照您的操作系统执行以下步骤：

### <a id="windows-kurulumu"></a> 🪟 Windows 安装

1. **启动：** 双击 `windows.bat`。
   > *首次运行时，脚本会自动下载并配置便携版 Node.js 环境以及适合您系统的 GPU/CPU 引擎。*
2. **添加模型：** 把已下载的模型放入相应文件夹，或在 **Model Yöneticisi**（模型管理器）标签页中一键下载。
3. **开始使用：** 浏览器会自动打开 `http://localhost:1420`。

---

### <a id="linux-kurulumu"></a> 🐧 Linux 安装

#### 1. 标准终端安装与启动
在 Ubuntu、Debian、Fedora、Arch、Linux Mint 等发行版上通过终端安装：

1. **克隆仓库：**
   ```bash
   git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
   cd SansursuzLokalAIStudyosu-DDYZ
   ```

2. **授予执行权限：**
   ```bash
   chmod +x linux.sh scripts/setup/*.sh
   ```

3. **启动应用：**
   ```bash
   ./linux.sh
   ```
   > [!NOTE]
   > **首次运行：** 脚本会把 Linux 便携版 Node.js 环境和 GPU/CPU 引擎自动安装到 `app/` 文件夹，并打开浏览器。
   > - **NVIDIA 用户：** 自动检测或安装 CUDA 加速。
   > - **AMD Radeon GPU：** 运行 `./linux.sh --max-perf` 可添加 ROCm 支持。
   > - **Intel Core Ultra NPU：** 使用 `./linux.sh --setup-openvino` 启用 OpenVINO NPU 支持。

4. **加载模型：** 在 **Model Yöneticisi**（模型管理器）标签页中一键下载，或把自己的模型移动到 `app/models/` 或 `app/llm-models/`。

#### 2. 安装到 U 盘 / 移动硬盘（便携使用）
本项目 **100% 自成一体（self-contained）**，不会在操作系统中安装任何全局软件包。所有引擎、设置和下载的模型都保存在项目自己的文件夹（`app/`）中，因此可以直接从 U 盘或移动 SSD 即插即用。

* **⚠️ U 盘文件系统格式（重要）：**
  * **不要使用 FAT32：** FAT32 不支持**大于 4 GB** 的单个文件。AI 模型通常为 4-8 GB 或更大，下载会中途失败。
  * **推荐格式：** 需要在 Windows 和 Linux 之间共用时选 **exFAT** 或 **NTFS**，只在 Linux 上使用时选 **ext4**（建议使用 USB 3.0+ 或移动 SSD）。

* **从 U 盘运行的步骤：**
  1. 插入 U 盘，并在终端中进入其目录：
     ```bash
     cd /media/$USER/USB_DISKINIZIN_ADI/
     ```
  2. 把项目直接克隆到 U 盘：
     ```bash
     git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
     cd SansursuzLokalAIStudyosu-DDYZ
     ```
  3. 启动：
     ```bash
     bash linux.sh
     ```
     > [!TIP]
     > **如果出现权限错误：** 某些 Linux 发行版出于安全考虑，会以 `noexec` 选项挂载外接 USB 磁盘。如果 `./linux.sh` 被拒绝，请直接用 `bash linux.sh` 启动。

---

### <a id="macos-kurulumu"></a> 🍏 macOS 安装

1. **授予执行权限：** 打开终端，在项目文件夹中运行：
   ```bash
   chmod +x mac.sh
   ```
2. **启动：**
   ```bash
   ./mac.sh
   ```
   > 预编译的 macOS 引擎针对 **Apple Silicon（M1、M2、M3、M4 或更新）** 进行了优化，并使用 **Metal** GPU 加速。
3. **开始使用：** 在浏览器中打开 `http://localhost:1420`。

---

## <a id="donanim"></a> 🖥️ 硬件兼容性与加速

### Windows 硬件支持

| 显卡 / 硬件 | 使用的技术 | 加速状态 | 说明 |
| :--- | :--- | :--- | :--- |
| **NVIDIA RTX / GTX** | CUDA | 🟢 原生硬件 | 借助 CUDA 12 优化获得最高性能（`sd-cuda.exe`）。 |
| **AMD Radeon** | Vulkan | 🟢 原生硬件 | 借助 Vulkan API 加速获得高性能（`sd-vulkan.exe`）。 |
| **Intel Arc / Iris Xe** | Vulkan | 🟢 原生硬件 | Intel GPU 使用 Vulkan 加速。 |
| **集成显卡 / 仅 CPU** | CPU | 🟡 CPU 模式 | 在没有硬件加速的情况下使用 CPU 核心运行（较慢）。 |

### Linux 硬件支持

| 显卡 / 硬件 | 主要引擎 | 备用引擎 | 说明 |
| :--- | :--- | :--- | :--- |
| **NVIDIA** | CUDA / Vulkan | Vulkan / CPU | 自动检测 NVIDIA 显卡。安装现成的 CUDA 二进制文件，或从源码编译。 |
| **AMD Radeon** | ROCm | Vulkan | 如果已安装 ROCm 驱动，可获得最佳 AMD 性能。 |
| **Intel Arc / 集成显卡** | Vulkan | CPU | 通过 Vulkan API 支持多家厂商。 |
| **Intel Core Ultra NPU** | OpenVINO NPU | CPU | 需要 Intel Linux NPU 驱动、kernel 6.6+ 以及 `./linux.sh --setup-openvino`。 |
| **仅 CPU** | CPU | - | 可在所有系统的处理器上运行。 |

### macOS 硬件支持

| 硬件架构 | 主要加速方式 | 说明 |
| :--- | :--- | :--- |
| **Apple Silicon (M1 - M4)** | Metal GPU / Neural Engine | 官方 ARM64 引擎，内存和 GPU 效率出色。 |

---

## <a id="sss"></a> ❓ 故障排除与常见问题

* **重置和修复环境：**  
  如果某个组件下载不完整，或您想清理环境，请运行 `scripts/reset/reset.ps1`（Windows）或 `scripts/reset/reset.sh`（Linux/macOS）。此操作**不会**删除您的模型或生成的图像，只会更新引擎和缓存。

* **Linux `GLIBC_2.38 not found` 错误：**  
  预编译的 Linux 引擎需要较新的 `glibc 2.38+` 库（Ubuntu 24.04、Fedora 40+、Mint 22 等）。如果发行版较旧，请升级操作系统或从源码编译引擎。

* **端口冲突（端口被占用）：**  
  网页界面默认使用端口 `1420`。如果该端口已被占用，系统会自动寻找下一个空闲端口。

* **Linux 上双 GPU / 集成显卡的选择：**  
  在配有两块显卡的 Linux 笔记本上，可以这样启动应用，强制 Vulkan 引擎使用独立显卡：  
  `SD_VULKAN_DEVICE=vulkan1 ./linux.sh`

* **Windows `0xC0000135`（缺少 DLL）错误：**  
  表示系统缺少所需的显卡驱动或 Vulkan/CUDA 运行库。请更新显卡驱动（NVIDIA Game Ready / AMD Adrenalin）。

---

## <a id="derleme"></a> 🛠️ 从源码编译（高级）

如果您使用较旧的 Linux 发行版或特殊硬件，可以在自己的系统上从头编译后端引擎：

### 要求
* `git`、`cmake`、`make`（或 `ninja`）以及现代 C++17 编译器（`g++` / `clang++`）。
* **CUDA：** NVIDIA CUDA Toolkit（`nvcc`）。
* **Vulkan：** Vulkan SDK 和 `glslc` 软件包。

### 编译步骤：
```bash
# 1. 克隆源码仓库
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. 按您的硬件进行配置（选择一项）：
# CUDA (NVIDIA):
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan (AMD / Intel):
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal:
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. 开始编译
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. 把生成的二进制文件复制到项目的相应文件夹
cp bin/sd* /yol/SansursuzLokalAIStudyosu-DDYZ/app/backend/linux/vulkan/sd-vulkan
```

---

## <a id="lisans"></a> 📜 许可证

本项目采用 **[MIT 许可证](LICENSE)**。项目使用的 `stable-diffusion.cpp` 和 `llama.cpp` 拥有各自的开源许可证（MIT）。您下载的 AI 模型受其各自使用条款约束。

---

## <a id="tesekkur"></a> 🤝 致谢

本项目基于 [techjarves](https://github.com/techjarves) 开发的原项目 **[Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)** 重构而成，翻译为土耳其语并增加了新功能。感谢 **techjarves** 对开源世界的宝贵贡献。

* **原项目：** [techjarves/Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)
* **此版本：** 包含土耳其语界面、模型下载优化、更好的一键模型管理以及更多平台支持。

---

## <a id="iletisim"></a> 📢 联系与社区

* 📺 **我们的 YouTube 频道：** [Derine Dalıyoruz: Yapay Zeka (DD:YZ)](https://www.youtube.com/@derinedaliyoruzyapayzeka)
* 📧 **电子邮件：** [divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)

如果您喜欢这个项目，欢迎在 GitHub 上点一颗 **⭐ 星**，并订阅我们的 YouTube 频道！
