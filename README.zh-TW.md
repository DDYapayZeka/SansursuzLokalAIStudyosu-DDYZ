[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · **繁體中文**

# Sansürsüz Lokal AI Stüdyosu - DD:YZ

<p align="center">
  <img src="logo.png" alt="Sansürsüz Lokal AI Stüdyosu - DD:YZ logo" width="180" />
</p>

<p align="center">
  <strong>適用於 Windows、Linux 和 macOS 的完全可攜、100% 本機執行的 AI 工作室，無需另行安裝：Stable Diffusion（圖片生成）、LLM（AI 聊天）、Whisper（語音轉文字）和 Kokoro（文字轉語音）。支援 NVIDIA/AMD/Intel GPU 和 Apple Silicon 加速。</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge&logo=offline" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://youtu.be/iykgwvycFio">📺 觀看安裝與介紹影片（DD:YZ 頻道，土耳其文）</a>
</p>

> ℹ️ 應用程式介面為土耳其文。下文中的選單名稱保留土耳其文原文，括號內為中文含義。

> [!IMPORTANT]
> ### ⚠️ 早期下載使用者的快速更新步驟（2026 年 10 月 25 日）
> **如果您在 2026 年 10 月 25 日之後下載了本專案，請忽略此部分；您使用的已經是最新的修補版本。**
>
> 如果您在 **2026 年 10 月 25 日之前**下載，只需完成以下 **3 個簡單步驟**，即可獲得已發布的 Node.js（CVE-2026-111497、CVE-2026-105482 等）和伺服器安全修補程式 *（您下載的 AI 模型和生成結果不會被刪除）*：
>
> 1. **更新檔案：** 執行 `git pull`，或從 GitHub 下載新程式碼並覆蓋到現有資料夾。
> 2. **刪除舊的 Node.js 資料夾：**
>    * **Windows：** 刪除 `app/tools/node-win` 資料夾。
>    * **Linux：** 刪除 `app/tools/node-linux` 資料夾。
>    * **macOS：** 刪除 `app/tools/node-mac` 資料夾。
> 3. **啟動專案：** 執行 `windows.bat`（或 `linux.sh` / `mac.sh`）。系統會偵測到缺失的資料夾，並自動下載已修補的 **Node.js v22.23.4 LTS**。

---

## 📑 目錄

* [Sansürsüz Lokal AI Stüdyosu 是什麼？](#nedir)
* [主要特點](#ozellikler)
* [安全與更新公告（2026 年 10 月 25 日）](#guvenlik)
* [工作區與引擎架構](#mimari)
* [支援的模型](#modeller)
* [資料夾結構](#yapi)
* [快速開始（安裝與執行）](#baslarken)
  * [Windows 安裝](#windows-kurulumu)
  * [Linux 安裝](#linux-kurulumu)
  * [macOS 安裝](#macos-kurulumu)
* [硬體相容性與加速](#donanim)
* [故障排除與常見問題](#sss)
* [從原始碼編譯（進階）](#derleme)
* [授權條款](#lisans)
* [致謝](#tesekkur)
* [聯絡與社群](#iletisim)

---

## <a id="nedir"></a> 💡 Sansürsüz Lokal AI Stüdyosu 是什麼？

**Sansürsüz Lokal AI Stüdyosu - DD:YZ**（土耳其文，意為「無審查本機 AI 工作室」）是適用於 Windows、Linux 和 macOS 的一體化本機 AI 中心，完全離線、可攜、自成一體（*self-contained*）。與雲端服務不同，它完全在您自己的硬體上執行，沒有審查、內容過濾、資料追蹤、訂閱費用，也不強制登入。

它把四項主要的本機 AI 功能集中在一個簡單易用的桌面介面中：

1. 🎨 **圖片生成（Stable Diffusion）：** 使用 `.safetensors`、`.gguf` 或 `.ckpt` 模型離線生成和編輯高品質、無審查的圖片。
2. 💬 **文字聊天（LLM）：** 借助官方高效能的 `llama.cpp`，用開放原始碼語言模型（GGUF 格式）進行完全私密、不受限制的聊天。
3. 🎙️ **語音轉文字（Whisper STT）：** 用內建的 `whisper.cpp` 引擎把錄音、麥克風輸入和對話轉換為文字。
4. 🔊 **文字轉語音（Kokoro TTS）：** 使用 `Kokoro-82M` ONNX 模型，離線以自然的聲音朗讀 AI 的文字回答。

---

## <a id="ozellikler"></a> ✨ 主要特點

* 🔒 **100% 離線且私密：** 所有 AI 推論都在本機硬體上完成。無需連網、遙測、雲端紀錄或 API 金鑰。
* 📦 **免安裝煩惱（可攜）：** 無需在系統中安裝 Node.js、Python 或複雜的套件。專案位於一個獨立資料夾中，甚至可以從隨身碟執行。
* ⚡ **自動硬體加速：** 自動偵測系統，並啟用 NVIDIA（CUDA）、AMD（ROCm / Vulkan）、Intel（Vulkan / OpenVINO NPU）或 Apple Silicon（Metal）加速。
* 📥 **內建模型管理器：** 在應用程式內一鍵下載並管理 Hugging Face 上的開放模型。
* 📊 **即時效能監控：** 在網頁介面中即時查看 CPU、RAM、GPU 和 VRAM 的使用情況。
* 🖼️ **本機作品庫：** 自動整理並儲存所有生成的圖片、提示詞參數和 JSON 中繼資料。

---

## <a id="guvenlik"></a> 🛡️ 安全與更新公告（2026 年 10 月 25 日）

2026 年 10 月 25 日，專案依據 10 月 21 日至 25 日發布的安全公告完成了檢查。可攜版 Node.js 升級到 `v22.23.4 LTS`，`vite` 升級到 `^8.3.3`；本機伺服器僅監聽 `127.0.0.1`，並加入路徑遍歷防護；網頁搜尋模組加強了 SSRF 防護。同一週公布的 PHP 漏洞不影響本專案，因為專案中沒有 PHP。完整報告見[土耳其文 README](README.md#guvenlik)。

---

## <a id="mimari"></a> 🏗️ 工作區與引擎架構

為避免浪費記憶體（RAM）和顯示記憶體（VRAM），文字引擎與圖片引擎預設互斥執行。您可以在介面中一鍵切換工作區：

* **圖片生成工作區：** 使用經過最佳化的 `stable-diffusion.cpp` 引擎。圖片模型存放在 `app/models/`。
* **文字聊天工作區：** 使用可攜式 `llama.cpp` 伺服器引擎。語言模型（`.gguf`）存放在 `app/llm-models/`。
* **語音辨識（Whisper）：** 使用 `whisper.cpp` 引擎處理麥克風或音訊檔案（`app/speech-models/`）。
* **語音回答（Kokoro TTS）：** 使用 `kokoro-js` 執行環境把文字轉換為自然的語音（`app/tts-models/`）。

---

## <a id="modeller"></a> 🧠 支援的模型

本應用程式針對可由內建引擎直接載入的單一檔案本機模型進行了最佳化。

### 圖片生成模型

| 模型類型 | 支援情況 | 檔案位置 | 說明 |
| :--- | :--- | :--- | :--- |
| **Stable Diffusion 1.5 Checkpoint** | ✅ 完全支援 | `app/models/` | 速度最快、相容性最好。使用 `.safetensors` 或 `.ckpt` 檔案。 |
| **SDXL Checkpoint** | ✅ 完全支援 | `app/models/` | 高解析度、高品質。比 SD 1.5 需要更多顯示記憶體。 |
| **單一檔案 SD/SDXL GGUF** | ⚠️ 有限支援 | `app/models/` | 僅支援打包為獨立單一檔案的 GGUF checkpoint。 |
| **OpenVINO 圖片模型** | ⚡ Intel NPU | `app/openvino-models/` | 完成 Intel Core Ultra NPU 設定後，可在 Model Yöneticisi（模型管理器）中下載。 |
| **CoreML 圖片模型** | 🍎 Apple Silicon | `app/models/` | 在 macOS 上借助 Apple Silicon 和 CoreML 最佳化執行。 |
| **多檔案的 Flux、Hunyuan、Wan、Z-Image** | ❌ 不支援 | - | 需要單獨的擴散、VAE 和 text-encoder 檔案的複雜工作流程無法一鍵載入。 |
| **LoRA / ControlNet / 單獨的 VAE** | ❌ 不支援 | - | 輔助元件不能作為獨立模型啟動。 |

#### 模型管理器中推薦的部分圖片模型：

| 模型名稱 | 檔名 | 架構 | 大小 | 推薦用途 |
| :--- | :--- | :--- | :--- | :--- |
| **Juggernaut XL v9 Lightning** | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | 高品質的照片級寫實人像和風景（快速，4-8 步）。 |
| **DreamShaper XL Lightning** | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | 插畫、數位藝術、奇幻和 3D 渲染風格作品。 |
| **DreamShaper 8** | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | 快速、低顯示記憶體佔用的通用生成，適合入門和中端 GPU。 |
| **CyberRealistic V8** | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | 輕量級 SD 1.5 模型，適合寫實的人物和環境細節。 |
| **Rev Animated** | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | 動漫、風格化繪畫和動畫風格的圖片。 |

---

### 文字、語音辨識與語音合成模型

| 工作區 | 支援的格式 | 檔案位置 | 說明 |
| :--- | :--- | :--- | :--- |
| **文字聊天（LLM）** | `.gguf` (llama.cpp) | `app/llm-models/` | 所有 GGUF 格式的開放語言模型：Qwen 2.5、Llama 3、Mistral、Gemma 等。如需圖片理解（Vision），可新增相符的 `mmproj` 檔案。 |
| **語音轉文字（STT）** | whisper.cpp `.bin` | `app/speech-models/` | GGML 格式的 Whisper 模型（`base`、`small`、`medium` 等）。 |
| **文字轉語音（TTS）** | Kokoro `.json` 與權重 | `app/tts-models/` | 內建 Kokoro 執行環境，聲音自然。沒有土耳其文聲音。 |

---

## <a id="yapi"></a> 📁 資料夾結構

```text
SansursuzLokalAIStudyosu-DDYZ/
├── windows.bat                # Windows 啟動器（按兩下開啟）
├── linux.sh                   # Linux 啟動器（在終端機中執行）
├── mac.sh                     # macOS 啟動器（在終端機中執行）
├── LICENSE                    # MIT 開放原始碼授權條款
├── README.md                  # 詳細的土耳其文文件
├── scripts/
│   ├── setup/                 # 各平台的自動安裝指令碼
│   ├── reset/                 # 全新安裝與環境重置工具
│   ├── server/                # Node.js 本機網頁伺服器與處理程序管理
│   └── build/                 # 可選的原始碼編譯輔助工具
└── app/
    ├── frontend/              # 網頁介面原始碼（React + Vite）
    ├── models/                # 圖片模型（.safetensors, .ckpt）
    ├── llm-models/            # 語言模型（.gguf）
    ├── speech-models/         # Whisper 語音模型（.bin）
    ├── tts-models/            # Kokoro 語音合成模型
    └── outputs/               # 生成的圖片及其參數
```

---

## <a id="baslarken"></a> 🚀 快速開始（安裝與執行）

請先確認已安裝現代瀏覽器（Chrome、Edge、Brave、Firefox 等），然後按照您的作業系統執行以下步驟：

### <a id="windows-kurulumu"></a> 🪟 Windows 安裝

1. **啟動：** 按兩下 `windows.bat`。
   > *首次執行時，指令碼會自動下載並配置可攜版 Node.js 環境以及適合您系統的 GPU/CPU 引擎。*
2. **新增模型：** 把已下載的模型放入相應資料夾，或在 **Model Yöneticisi**（模型管理器）分頁中一鍵下載。
3. **開始使用：** 瀏覽器會自動開啟 `http://localhost:1420`。

---

### <a id="linux-kurulumu"></a> 🐧 Linux 安裝

#### 1. 標準終端機安裝與啟動
在 Ubuntu、Debian、Fedora、Arch、Linux Mint 等發行版上透過終端機安裝：

1. **複製儲存庫：**
   ```bash
   git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
   cd SansursuzLokalAIStudyosu-DDYZ
   ```

2. **授予執行權限：**
   ```bash
   chmod +x linux.sh scripts/setup/*.sh
   ```

3. **啟動應用程式：**
   ```bash
   ./linux.sh
   ```
   > [!NOTE]
   > **首次執行：** 指令碼會把 Linux 可攜版 Node.js 環境和 GPU/CPU 引擎自動安裝到 `app/` 資料夾，並開啟瀏覽器。
   > - **NVIDIA 使用者：** 自動偵測或安裝 CUDA 加速。
   > - **AMD Radeon GPU：** 執行 `./linux.sh --max-perf` 可新增 ROCm 支援。
   > - **Intel Core Ultra NPU：** 使用 `./linux.sh --setup-openvino` 啟用 OpenVINO NPU 支援。

4. **載入模型：** 在 **Model Yöneticisi**（模型管理器）分頁中一鍵下載，或把自己的模型移動到 `app/models/` 或 `app/llm-models/`。

#### 2. 安裝到隨身碟 / 外接硬碟（可攜使用）
本專案 **100% 自成一體（self-contained）**，不會在作業系統中安裝任何全域套件。所有引擎、設定和下載的模型都儲存在專案自己的資料夾（`app/`）中，因此可以直接從隨身碟或外接 SSD 隨插即用。

* **⚠️ 隨身碟檔案系統格式（重要）：**
  * **不要使用 FAT32：** FAT32 不支援**大於 4 GB** 的單個檔案。AI 模型通常為 4-8 GB 或更大，下載會中途失敗。
  * **推薦格式：** 需要在 Windows 和 Linux 之間共用時選 **exFAT** 或 **NTFS**，只在 Linux 上使用時選 **ext4**（建議使用 USB 3.0+ 或外接 SSD）。

* **從隨身碟執行的步驟：**
  1. 插入隨身碟，並在終端機中進入其目錄：
     ```bash
     cd /media/$USER/USB_DISKINIZIN_ADI/
     ```
  2. 把專案直接複製到隨身碟：
     ```bash
     git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
     cd SansursuzLokalAIStudyosu-DDYZ
     ```
  3. 啟動：
     ```bash
     bash linux.sh
     ```
     > [!TIP]
     > **如果出現權限錯誤：** 某些 Linux 發行版出於安全考慮，會以 `noexec` 選項掛載外接 USB 磁碟。如果 `./linux.sh` 被拒絕，請直接用 `bash linux.sh` 啟動。

---

### <a id="macos-kurulumu"></a> 🍏 macOS 安裝

1. **授予執行權限：** 開啟終端機，在專案資料夾中執行：
   ```bash
   chmod +x mac.sh
   ```
2. **啟動：**
   ```bash
   ./mac.sh
   ```
   > 預編譯的 macOS 引擎針對 **Apple Silicon（M1、M2、M3、M4 或更新）** 進行了最佳化，並使用 **Metal** GPU 加速。
3. **開始使用：** 在瀏覽器中開啟 `http://localhost:1420`。

---

## <a id="donanim"></a> 🖥️ 硬體相容性與加速

### Windows 硬體支援

| 顯示卡 / 硬體 | 使用的技術 | 加速狀態 | 說明 |
| :--- | :--- | :--- | :--- |
| **NVIDIA RTX / GTX** | CUDA | 🟢 原生硬體 | 借助 CUDA 12 最佳化獲得最高效能（`sd-cuda.exe`）。 |
| **AMD Radeon** | Vulkan | 🟢 原生硬體 | 借助 Vulkan API 加速獲得高效能（`sd-vulkan.exe`）。 |
| **Intel Arc / Iris Xe** | Vulkan | 🟢 原生硬體 | Intel GPU 使用 Vulkan 加速。 |
| **內建顯示卡 / 僅 CPU** | CPU | 🟡 CPU 模式 | 在沒有硬體加速的情況下使用 CPU 核心執行（較慢）。 |

### Linux 硬體支援

| 顯示卡 / 硬體 | 主要引擎 | 備用引擎 | 說明 |
| :--- | :--- | :--- | :--- |
| **NVIDIA** | CUDA / Vulkan | Vulkan / CPU | 自動偵測 NVIDIA 顯示卡。安裝現成的 CUDA 二進位檔案，或從原始碼編譯。 |
| **AMD Radeon** | ROCm | Vulkan | 如果已安裝 ROCm 驅動程式，可獲得最佳 AMD 效能。 |
| **Intel Arc / 內建顯示卡** | Vulkan | CPU | 透過 Vulkan API 支援多家廠商。 |
| **Intel Core Ultra NPU** | OpenVINO NPU | CPU | 需要 Intel Linux NPU 驅動程式、kernel 6.6+ 以及 `./linux.sh --setup-openvino`。 |
| **僅 CPU** | CPU | - | 可在所有系統的處理器上執行。 |

### macOS 硬體支援

| 硬體架構 | 主要加速方式 | 說明 |
| :--- | :--- | :--- |
| **Apple Silicon (M1 - M4)** | Metal GPU / Neural Engine | 官方 ARM64 引擎，記憶體和 GPU 效率出色。 |

---

## <a id="sss"></a> ❓ 故障排除與常見問題

* **重置和修復環境：**  
  如果某個元件下載不完整，或您想清理環境，請執行 `scripts/reset/reset.ps1`（Windows）或 `scripts/reset/reset.sh`（Linux/macOS）。此操作**不會**刪除您的模型或生成的圖片，只會更新引擎和快取。

* **Linux `GLIBC_2.38 not found` 錯誤：**  
  預編譯的 Linux 引擎需要較新的 `glibc 2.38+` 庫（Ubuntu 24.04、Fedora 40+、Mint 22 等）。如果發行版較舊，請升級作業系統或從原始碼編譯引擎。

* **連接埠衝突（連接埠被佔用）：**  
  網頁介面預設使用連接埠 `1420`。如果該連接埠已被佔用，系統會自動尋找下一個空閒連接埠。

* **Linux 上雙 GPU / 內建顯示卡的選擇：**  
  在配有兩張顯示卡的 Linux 筆記型電腦上，可以這樣啟動應用程式，強制 Vulkan 引擎使用獨立顯示卡：  
  `SD_VULKAN_DEVICE=vulkan1 ./linux.sh`

* **Windows `0xC0000135`（缺少 DLL）錯誤：**  
  表示系統缺少所需的顯示卡驅動程式或 Vulkan/CUDA 執行階段元件。請更新顯示卡驅動程式（NVIDIA Game Ready / AMD Adrenalin）。

---

## <a id="derleme"></a> 🛠️ 從原始碼編譯（進階）

如果您使用較舊的 Linux 發行版或特殊硬體，可以在自己的系統上從頭編譯後端引擎：

### 要求
* `git`、`cmake`、`make`（或 `ninja`）以及現代 C++17 編譯器（`g++` / `clang++`）。
* **CUDA：** NVIDIA CUDA Toolkit（`nvcc`）。
* **Vulkan：** Vulkan SDK 和 `glslc` 套件。

### 編譯步驟：
```bash
# 1. 複製原始碼儲存庫
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. 按您的硬體進行配置（選擇一項）：
# CUDA (NVIDIA):
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan (AMD / Intel):
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal:
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. 開始編譯
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. 把生成的二進位檔案複製到專案的相應資料夾
cp bin/sd* /yol/SansursuzLokalAIStudyosu-DDYZ/app/backend/linux/vulkan/sd-vulkan
```

---

## <a id="lisans"></a> 📜 授權條款

本專案採用 **[MIT 授權條款](LICENSE)**。專案使用的 `stable-diffusion.cpp` 和 `llama.cpp` 擁有各自的開放原始碼授權條款（MIT）。您下載的 AI 模型受其各自使用條款約束。

---

## <a id="tesekkur"></a> 🤝 致謝

本專案基於 [techjarves](https://github.com/techjarves) 開發的原專案 **[Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)** 重構而成，翻譯為土耳其文並增加了新功能。感謝 **techjarves** 對開放原始碼世界的寶貴貢獻。

* **原專案：** [techjarves/Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)
* **此版本：** 包含土耳其文介面、模型下載最佳化、更好的一鍵模型管理以及更多平台支援。

---

## <a id="iletisim"></a> 📢 聯絡與社群

* 📺 **我們的 YouTube 頻道：** [Derine Dalıyoruz: Yapay Zeka (DD:YZ)](https://www.youtube.com/@derinedaliyoruzyapayzeka)
* 📧 **電子郵件：** [divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)

如果您喜歡這個專案，歡迎在 GitHub 上點一顆 **⭐ 星**，並訂閱我們的 YouTube 頻道！
