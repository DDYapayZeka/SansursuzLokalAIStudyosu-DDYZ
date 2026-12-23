[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · **Bahasa Indonesia** · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Sansürsüz Lokal AI Stüdyosu - DD:YZ

<p align="center">
  <img src="logo.png" alt="Sansürsüz Lokal AI Stüdyosu - DD:YZ logo" width="180" />
</p>

<p align="center">
  <strong>Studio AI yang sepenuhnya portabel dan 100% lokal untuk Windows, Linux, dan macOS, tanpa pemasangan terpisah: Stable Diffusion (pembuatan gambar), LLM (chat AI), Whisper (suara ke teks), dan Kokoro (teks ke suara). Berjalan dengan akselerasi GPU NVIDIA/AMD/Intel dan Apple Silicon.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge&logo=offline" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://youtu.be/iykgwvycFio">📺 Tonton video pemasangan dan pengenalan (kanal DD:YZ, bahasa Turki)</a>
</p>

> ℹ️ Antarmuka aplikasi ini berbahasa Turki. Nama menu di bawah ditulis dalam bahasa Turki, dengan artinya di dalam kurung.

> [!IMPORTANT]
> ### ⚠️ Pembaruan cepat untuk yang sudah mengunduh sebelumnya (25 Oktober 2026)
> **Jika Anda mengunduh proyek setelah 25 Oktober 2026, abaikan bagian ini; Anda sudah punya versi terbaru yang sudah ditambal.**
>
> Jika Anda mengunduhnya **sebelum 25 Oktober 2026**, cukup lakukan **3 langkah mudah** ini untuk mendapatkan tambalan keamanan Node.js (CVE-2026-111497, CVE-2026-105482, dll.) dan server *(model AI dan hasil Anda tidak akan terhapus)*:
>
> 1. **Perbarui file:** jalankan `git pull`, atau unduh kode baru dari GitHub dan salin menimpa folder Anda.
> 2. **Hapus folder Node.js lama:**
>    * **Windows:** hapus folder `app/tools/node-win`.
>    * **Linux:** hapus folder `app/tools/node-linux`.
>    * **macOS:** hapus folder `app/tools/node-mac`.
> 3. **Jalankan proyek:** jalankan `windows.bat` (atau `linux.sh` / `mac.sh`). Folder yang hilang akan terdeteksi dan versi yang sudah ditambal, **Node.js v22.23.4 LTS**, diunduh otomatis.

---

## 📑 Daftar isi

* [Apa itu Sansürsüz Lokal AI Stüdyosu?](#nedir)
* [Fitur utama](#ozellikler)
* [Pemberitahuan keamanan dan pembaruan (25 Oktober 2026)](#guvenlik)
* [Ruang kerja dan arsitektur mesin](#mimari)
* [Model yang didukung](#modeller)
* [Struktur folder](#yapi)
* [Memulai (pemasangan dan menjalankan)](#baslarken)
  * [Pemasangan di Windows](#windows-kurulumu)
  * [Pemasangan di Linux](#linux-kurulumu)
  * [Pemasangan di macOS](#macos-kurulumu)
* [Kompatibilitas perangkat keras dan akselerasi](#donanim)
* [Pemecahan masalah dan tanya jawab](#sss)
* [Kompilasi dari kode sumber (lanjutan)](#derleme)
* [Lisensi](#lisans)
* [Terima kasih dan atribusi](#tesekkur)
* [Kontak dan komunitas](#iletisim)

---

## <a id="nedir"></a> 💡 Apa itu Sansürsüz Lokal AI Stüdyosu?

**Sansürsüz Lokal AI Stüdyosu - DD:YZ** (bahasa Turki untuk "Studio AI Lokal Tanpa Sensor") adalah pusat AI lokal serbaguna untuk Windows, Linux, dan macOS yang sepenuhnya offline, portabel, dan mandiri (*self-contained*). Berbeda dengan layanan cloud, studio ini berjalan sepenuhnya di perangkat Anda sendiri, tanpa sensor, penyaringan konten, pelacakan, biaya langganan, atau kewajiban login.

Empat kemampuan utama AI lokal ada dalam satu antarmuka desktop yang mudah dipakai:

1. 🎨 **Pembuatan gambar (Stable Diffusion):** buat dan edit gambar berkualitas tinggi tanpa sensor secara offline dengan model `.safetensors`, `.gguf`, atau `.ckpt`.
2. 💬 **Chat teks (LLM):** chat secara pribadi dan tanpa batas dengan model bahasa open source (format GGUF) berkat `llama.cpp` resmi yang berperforma tinggi.
3. 🎙️ **Suara ke teks (Whisper STT):** ubah rekaman, input mikrofon, dan percakapan menjadi teks dengan mesin bawaan `whisper.cpp`.
4. 🔊 **Teks ke suara (Kokoro TTS):** dengarkan jawaban AI secara offline dengan suara alami memakai model ONNX `Kokoro-82M`.

---

## <a id="ozellikler"></a> ✨ Fitur utama

* 🔒 **100% offline dan pribadi:** semua inferensi AI terjadi di perangkat Anda. Tidak perlu koneksi internet, telemetri, log cloud, atau kunci API.
* 📦 **Tanpa repot memasang (portabel):** tidak perlu memasang Node.js, Python, atau paket rumit di sistem. Proyek berada di satu folder mandiri dan bahkan bisa dijalankan dari USB.
* ⚡ **Akselerasi perangkat keras otomatis:** mendeteksi sistem Anda dan mengaktifkan NVIDIA (CUDA), AMD (ROCm / Vulkan), Intel (Vulkan / OpenVINO NPU), atau Apple Silicon (Metal).
* 📥 **Pengelola model bawaan:** unduh dan kelola model terbuka dari Hugging Face dengan satu klik langsung di aplikasi.
* 📊 **Pemantau performa langsung:** lihat pemakaian CPU, RAM, GPU, dan VRAM secara langsung di antarmuka web.
* 🖼️ **Galeri hasil lokal:** menyimpan semua gambar, parameter prompt, dan metadata JSON dalam galeri yang rapi.

---

## <a id="guvenlik"></a> 🛡️ Pemberitahuan keamanan dan pembaruan (25 Oktober 2026)

Pada 25 Oktober 2026 proyek ini diperiksa berdasarkan buletin keamanan yang terbit antara 21 dan 25 Oktober. Node.js portabel dinaikkan ke `v22.23.4 LTS` dan `vite` ke `^8.3.3`, server lokal dibatasi ke `127.0.0.1` dan dilindungi dari path traversal, dan modul pencarian web diperkuat terhadap SSRF. Celah PHP yang diumumkan pada minggu yang sama tidak memengaruhi proyek ini karena tidak ada PHP di dalamnya. Laporan lengkap ada di [README berbahasa Turki](README.md#guvenlik).

---

## <a id="mimari"></a> 🏗️ Ruang kerja dan arsitektur mesin

Agar RAM dan memori grafis (VRAM) tidak terpakai sia-sia, mesin teks dan gambar secara bawaan tidak berjalan bersamaan. Anda bisa berpindah ruang kerja dengan satu klik di antarmuka:

* **Ruang kerja pembuatan gambar:** memakai mesin `stable-diffusion.cpp` yang dioptimalkan. Model gambar disimpan di `app/models/`.
* **Ruang kerja chat teks:** memakai mesin server portabel `llama.cpp`. Model bahasa (`.gguf`) disimpan di `app/llm-models/`.
* **Pengenalan suara (Whisper):** memakai mesin `whisper.cpp` untuk mikrofon atau file audio (`app/speech-models/`).
* **Jawaban bersuara (Kokoro TTS):** memakai runtime `kokoro-js` untuk mengubah teks menjadi suara alami (`app/tts-models/`).

---

## <a id="modeller"></a> 🧠 Model yang didukung

Aplikasi ini dioptimalkan untuk model lokal satu file yang bisa langsung dimuat oleh mesin bawaan.

### Model pembuatan gambar

| Jenis model | Dukungan | Lokasi file | Catatan |
| :--- | :--- | :--- | :--- |
| **Stable Diffusion 1.5 Checkpoint** | ✅ Didukung penuh | `app/models/` | Kecepatan dan kompatibilitas tertinggi. Memakai file `.safetensors` atau `.ckpt`. |
| **SDXL Checkpoint** | ✅ Didukung penuh | `app/models/` | Resolusi dan kualitas tinggi. Butuh VRAM lebih besar daripada SD 1.5. |
| **GGUF SD/SDXL satu file** | ⚠️ Terbatas | `app/models/` | Hanya checkpoint GGUF yang dikemas sebagai satu file mandiri yang didukung. |
| **Model gambar OpenVINO** | ⚡ Intel NPU | `app/openvino-models/` | Bisa diunduh dari Model Yöneticisi (Pengelola model) setelah NPU Intel Core Ultra dipasang. |
| **Model gambar CoreML** | 🍎 Apple Silicon | `app/models/` | Berjalan di macOS dengan Apple Silicon dan optimasi CoreML. |
| **Flux, Hunyuan, Wan, Z-Image multi-file** | ❌ Tidak didukung | - | Alur kerja rumit yang butuh file difusi, VAE, dan text-encoder terpisah tidak bisa dimuat dengan satu klik. |
| **LoRA / ControlNet / VAE tersendiri** | ❌ Tidak didukung | - | Komponen pendukung tidak bisa dijalankan sebagai model mandiri. |

#### Beberapa model gambar yang disarankan di pengelola model:

| Nama model | Nama file | Arsitektur | Ukuran | Penggunaan yang disarankan |
| :--- | :--- | :--- | :--- | :--- |
| **Juggernaut XL v9 Lightning** | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | Potret dan pemandangan fotorealistis berkualitas tinggi (cepat, 4-8 langkah). |
| **DreamShaper XL Lightning** | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | Ilustrasi, seni digital, fantasi, dan hasil bergaya render 3D. |
| **DreamShaper 8** | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | Pembuatan serbaguna yang cepat dan hemat memori untuk GPU kelas pemula dan menengah. |
| **CyberRealistic V8** | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | Model SD 1.5 ringan untuk detail manusia dan lingkungan yang realistis. |
| **Rev Animated** | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | Gambar bergaya anime, gambar bergaya, dan animasi. |

---

### Model teks, pengenalan suara, dan sintesis suara

| Ruang kerja | Format yang didukung | Lokasi file | Catatan |
| :--- | :--- | :--- | :--- |
| **Chat teks (LLM)** | `.gguf` (llama.cpp) | `app/llm-models/` | Semua model bahasa terbuka berformat GGUF: Qwen 2.5, Llama 3, Mistral, Gemma, dan lainnya. Untuk kemampuan melihat gambar (vision), file `mmproj` yang cocok bisa ditambahkan. |
| **Suara ke teks (STT)** | whisper.cpp `.bin` | `app/speech-models/` | Model Whisper berformat GGML (`base`, `small`, `medium`, dll.). |
| **Teks ke suara (TTS)** | `.json` dan bobot Kokoro | `app/tts-models/` | Suara alami dengan runtime Kokoro bawaan. Tidak ada suara bahasa Turki. |

---

## <a id="yapi"></a> 📁 Struktur folder

```text
SansursuzLokalAIStudyosu-DDYZ/
├── windows.bat                # Peluncur Windows (klik dua kali untuk membuka)
├── linux.sh                   # Peluncur Linux (jalankan lewat terminal)
├── mac.sh                     # Peluncur macOS (jalankan lewat terminal)
├── LICENSE                    # Lisensi open source MIT
├── README.md                  # Dokumentasi lengkap berbahasa Turki
├── scripts/
│   ├── setup/                 # Skrip pemasangan otomatis untuk tiap platform
│   ├── reset/                 # Alat pemasangan bersih dan reset lingkungan
│   ├── server/                # Server web lokal Node.js dan pengelola proses
│   └── build/                 # Alat bantu opsional untuk kompilasi dari kode sumber
└── app/
    ├── frontend/              # Kode sumber antarmuka web (React + Vite)
    ├── models/                # Model gambar (.safetensors, .ckpt)
    ├── llm-models/            # Model bahasa (.gguf)
    ├── speech-models/         # Model suara Whisper (.bin)
    ├── tts-models/            # Model suara Kokoro
    └── outputs/               # Gambar yang dihasilkan dan parameternya
```

---

## <a id="baslarken"></a> 🚀 Memulai (pemasangan dan menjalankan)

Pastikan browser modern (Chrome, Edge, Brave, Firefox, dll.) sudah terpasang, lalu ikuti langkah untuk sistem operasi Anda:

### <a id="windows-kurulumu"></a> 🪟 Pemasangan di Windows

1. **Jalankan:** klik dua kali `windows.bat`.
   > *Saat pertama kali dijalankan, skrip otomatis mengunduh dan menyiapkan lingkungan Node.js portabel serta mesin GPU/CPU yang sesuai dengan sistem Anda.*
2. **Tambahkan model:** taruh model yang sudah diunduh ke folder yang sesuai, atau unduh dengan satu klik dari tab **Model Yöneticisi** (Pengelola model).
3. **Mulai gunakan:** `http://localhost:1420` akan terbuka otomatis di browser.

---

### <a id="linux-kurulumu"></a> 🐧 Pemasangan di Linux

#### 1. Pemasangan standar dan menjalankan lewat terminal
Untuk memasang lewat terminal di Ubuntu, Debian, Fedora, Arch, Linux Mint, dan distribusi serupa:

1. **Klon repositori:**
   ```bash
   git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
   cd SansursuzLokalAIStudyosu-DDYZ
   ```

2. **Beri izin eksekusi:**
   ```bash
   chmod +x linux.sh scripts/setup/*.sh
   ```

3. **Jalankan aplikasi:**
   ```bash
   ./linux.sh
   ```
   > [!NOTE]
   > **Pertama kali dijalankan:** skrip memasang lingkungan Node.js portabel untuk Linux dan mesin GPU/CPU di dalam `app/`, lalu membuka browser.
   > - **Pengguna NVIDIA:** akselerasi CUDA dideteksi atau dipasang otomatis.
   > - **GPU AMD Radeon:** jalankan `./linux.sh --max-perf` untuk menambahkan dukungan ROCm.
   > - **Intel Core Ultra NPU:** gunakan `./linux.sh --setup-openvino` untuk dukungan OpenVINO NPU.

4. **Muat model:** unduh dengan satu klik dari tab **Model Yöneticisi** (Pengelola model), atau pindahkan model Anda ke `app/models/` atau `app/llm-models/`.

#### 2. Pemasangan di USB / disk eksternal (pemakaian portabel)
Proyek ini **100% mandiri (self-contained)** dan tidak memasang paket global apa pun di sistem operasi. Semua mesin, pengaturan, dan model tersimpan di folder proyek sendiri (`app/`), sehingga studio bisa langsung dipakai dari USB atau SSD eksternal.

* **⚠️ Format sistem file USB (penting):**
  * **Jangan pakai FAT32:** FAT32 tidak mendukung satu file yang **lebih besar dari 4 GB**. Model AI umumnya berukuran 4-8 GB atau lebih, sehingga unduhan akan berhenti di tengah jalan.
  * **Format yang disarankan:** **exFAT** atau **NTFS** untuk dipakai bersama di Windows dan Linux, **ext4** jika hanya di Linux (disarankan USB 3.0+ atau SSD eksternal).

* **Menjalankan dari USB, langkah demi langkah:**
  1. Colokkan USB dan masuk ke foldernya lewat terminal:
     ```bash
     cd /media/$USER/USB_DISKINIZIN_ADI/
     ```
  2. Klon proyek langsung ke USB:
     ```bash
     git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
     cd SansursuzLokalAIStudyosu-DDYZ
     ```
  3. Jalankan:
     ```bash
     bash linux.sh
     ```
     > [!TIP]
     > **Jika muncul galat izin:** beberapa distribusi Linux memasang disk USB eksternal dengan opsi `noexec` demi keamanan. Jika `./linux.sh` ditolak, jalankan dengan `bash linux.sh`.

---

### <a id="macos-kurulumu"></a> 🍏 Pemasangan di macOS

1. **Beri izin eksekusi:** buka terminal dan jalankan di folder proyek:
   ```bash
   chmod +x mac.sh
   ```
2. **Jalankan:**
   ```bash
   ./mac.sh
   ```
   > Mesin macOS siap pakai dioptimalkan untuk **Apple Silicon (M1, M2, M3, M4, atau lebih baru)** dan memakai akselerasi GPU **Metal**.
3. **Mulai gunakan:** buka `http://localhost:1420` di browser.

---

## <a id="donanim"></a> 🖥️ Kompatibilitas perangkat keras dan akselerasi

### Dukungan perangkat keras Windows

| Kartu grafis / perangkat keras | Teknologi | Akselerasi | Catatan |
| :--- | :--- | :--- | :--- |
| **NVIDIA RTX / GTX** | CUDA | 🟢 Perangkat keras native | Performa tertinggi dengan optimasi CUDA 12 (`sd-cuda.exe`). |
| **AMD Radeon** | Vulkan | 🟢 Perangkat keras native | Performa tinggi dengan akselerasi API Vulkan (`sd-vulkan.exe`). |
| **Intel Arc / Iris Xe** | Vulkan | 🟢 Perangkat keras native | GPU Intel memakai akselerasi Vulkan. |
| **Grafis terintegrasi / hanya CPU** | CPU | 🟡 Mode CPU | Berjalan di inti CPU tanpa akselerasi perangkat keras (lebih lambat). |

### Dukungan perangkat keras Linux

| Kartu grafis / perangkat keras | Mesin utama | Mesin cadangan | Catatan |
| :--- | :--- | :--- | :--- |
| **NVIDIA** | CUDA / Vulkan | Vulkan / CPU | Kartu NVIDIA dideteksi otomatis. Memasang biner CUDA siap pakai atau mengompilasinya dari kode sumber. |
| **AMD Radeon** | ROCm | Vulkan | Memberi performa AMD tertinggi jika driver ROCm terpasang. |
| **Intel Arc / terintegrasi** | Vulkan | CPU | Dukungan berbagai produsen lewat API Vulkan. |
| **Intel Core Ultra NPU** | OpenVINO NPU | CPU | Butuh driver Intel NPU untuk Linux, kernel 6.6+, dan `./linux.sh --setup-openvino`. |
| **Hanya CPU** | CPU | - | Berjalan di prosesor pada semua sistem. |

### Dukungan perangkat keras macOS

| Arsitektur perangkat keras | Akselerasi utama | Catatan |
| :--- | :--- | :--- |
| **Apple Silicon (M1 - M4)** | Metal GPU / Neural Engine | Efisiensi memori dan GPU yang sangat baik dengan mesin ARM64 resmi. |

---

## <a id="sss"></a> ❓ Pemecahan masalah dan tanya jawab

* **Mereset dan memperbaiki lingkungan:**  
  Jika ada komponen yang terunduh tidak lengkap atau Anda ingin membersihkan lingkungan, jalankan `scripts/reset/reset.ps1` (Windows) atau `scripts/reset/reset.sh` (Linux/macOS). Ini **tidak** menghapus model atau gambar Anda; hanya mesin dan cache yang diperbarui.

* **Galat Linux `GLIBC_2.38 not found`:**  
  Mesin Linux siap pakai membutuhkan pustaka modern `glibc 2.38+` (Ubuntu 24.04, Fedora 40+, Mint 22, dll.). Jika distribusi Anda lebih lama, perbarui sistem operasi atau kompilasi mesin dari kode sumber.

* **Konflik port (port sedang dipakai):**  
  Antarmuka web secara bawaan memakai port `1420`. Jika sudah terpakai, sistem otomatis mencari port kosong berikutnya.

* **Memilih di antara dua GPU / grafis terintegrasi di Linux:**  
  Pada laptop Linux dengan dua kartu grafis, jalankan aplikasi seperti ini agar mesin Vulkan memakai kartu khusus (discrete):  
  `SD_VULKAN_DEVICE=vulkan1 ./linux.sh`

* **Galat Windows `0xC0000135` (DLL tidak ada):**  
  Artinya driver grafis yang dibutuhkan atau runtime Vulkan/CUDA belum ada di sistem. Perbarui driver grafis (NVIDIA Game Ready / AMD Adrenalin).

---

## <a id="derleme"></a> 🛠️ Kompilasi dari kode sumber (lanjutan)

Jika Anda memakai distribusi Linux lama atau perangkat keras khusus, Anda bisa mengompilasi mesin dari nol di sistem sendiri:

### Kebutuhan
* `git`, `cmake`, `make` (atau `ninja`), dan kompiler C++17 modern (`g++` / `clang++`).
* **Untuk CUDA:** NVIDIA CUDA Toolkit (`nvcc`).
* **Untuk Vulkan:** Vulkan SDK dan paket `glslc`.

### Langkah kompilasi:
```bash
# 1. Klon repositori sumber
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. Konfigurasikan sesuai perangkat keras (pilih salah satu):
# CUDA (NVIDIA):
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan (AMD / Intel):
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal:
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. Mulai kompilasi
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. Salin biner hasilnya ke folder proyek yang sesuai
cp bin/sd* /yol/SansursuzLokalAIStudyosu-DDYZ/app/backend/linux/vulkan/sd-vulkan
```

---

## <a id="lisans"></a> 📜 Lisensi

Proyek ini dirilis di bawah **[Lisensi MIT](LICENSE)**. Proyek `stable-diffusion.cpp` dan `llama.cpp` yang dipakai memiliki lisensi open source sendiri (MIT). Model AI yang Anda unduh tunduk pada ketentuan penggunaannya masing-masing.

---

## <a id="tesekkur"></a> 🤝 Terima kasih dan atribusi

Proyek ini adalah versi yang disusun ulang, diterjemahkan ke bahasa Turki, dan diperkaya fitur baru dari proyek asli **[Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)** karya [techjarves](https://github.com/techjarves). Terima kasih kepada **techjarves** atas kontribusi berharganya bagi dunia open source.

* **Proyek asli:** [techjarves/Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)
* **Versi ini:** antarmuka bahasa Turki, unduhan model yang dioptimalkan, pengelolaan model satu klik yang lebih baik, dan dukungan platform tambahan.

---

## <a id="iletisim"></a> 📢 Kontak dan komunitas

* 📺 **Kanal YouTube kami:** [Derine Dalıyoruz: Yapay Zeka (DD:YZ)](https://www.youtube.com/@derinedaliyoruzyapayzeka)
* 📧 **Email:** [divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)

Jika Anda suka proyek ini, dukung kami dengan **⭐ bintang** di GitHub dan berlangganan kanal YouTube kami!
