[Türkçe](README.md) · [English](README.en.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Sansürsüz Lokal AI Stüdyosu - DD:YZ

<p align="center">
  <img src="logo.png" alt="Sansürsüz Lokal AI Stüdyosu - DD:YZ logo" width="180" />
</p>

<p align="center">
  <strong>Vollständig portables, zu 100 % lokales KI-Studio für Windows, Linux und macOS, das keine separate Installation braucht: Stable Diffusion (Bilderzeugung), LLMs (KI-Chat), Whisper (Sprache zu Text) und Kokoro (Text zu Sprache). Läuft mit Beschleunigung durch NVIDIA-/AMD-/Intel-GPUs und Apple Silicon.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge&logo=offline" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://youtu.be/iykgwvycFio">📺 Installations- und Vorstellungsvideo ansehen (Kanal DD:YZ, auf Türkisch)</a>
</p>

> ℹ️ Die Oberfläche der App ist auf Türkisch. Menünamen stehen unten auf Türkisch, die Bedeutung in Klammern.

> [!IMPORTANT]
> ### ⚠️ Schnelles Update für frühere Downloads (25. Oktober 2026)
> **Wenn Sie das Projekt nach dem 25. Oktober 2026 heruntergeladen haben, überspringen Sie diesen Abschnitt; Sie haben bereits die aktuelle, gepatchte Version.**
>
> Haben Sie es **vor dem 25. Oktober 2026** heruntergeladen, führen Sie diese **3 einfachen Schritte** aus, um die Sicherheitspatches für Node.js (CVE-2026-111497, CVE-2026-105482 usw.) und den Server zu erhalten *(Ihre KI-Modelle und Ausgaben werden nicht gelöscht)*:
>
> 1. **Dateien aktualisieren:** Führen Sie `git pull` aus oder laden Sie den neuen Code von GitHub und kopieren Sie ihn über den vorhandenen Ordner.
> 2. **Alten Node.js-Ordner löschen:**
>    * **Windows:** Ordner `app/tools/node-win` löschen.
>    * **Linux:** Ordner `app/tools/node-linux` löschen.
>    * **macOS:** Ordner `app/tools/node-mac` löschen.
> 3. **Projekt starten:** Führen Sie `windows.bat` (oder `linux.sh` / `mac.sh`) aus. Der fehlende Ordner wird erkannt und das gepatchte **Node.js v22.23.4 LTS** automatisch geladen.

---

## 📑 Inhalt

* [Was ist Sansürsüz Lokal AI Stüdyosu?](#nedir)
* [Wichtigste Funktionen](#ozellikler)
* [Sicherheits- und Update-Hinweis (25. Oktober 2026)](#guvenlik)
* [Arbeitsbereiche und Engine-Architektur](#mimari)
* [Unterstützte Modelle](#modeller)
* [Ordnerstruktur](#yapi)
* [Erste Schritte (Installation und Start)](#baslarken)
  * [Installation unter Windows](#windows-kurulumu)
  * [Installation unter Linux](#linux-kurulumu)
  * [Installation unter macOS](#macos-kurulumu)
* [Hardware-Kompatibilität und Beschleunigung](#donanim)
* [Fehlerbehebung und häufige Fragen](#sss)
* [Aus dem Quellcode kompilieren (für Fortgeschrittene)](#derleme)
* [Lizenz](#lisans)
* [Dank und Quellen](#tesekkur)
* [Kontakt und Community](#iletisim)

---

## <a id="nedir"></a> 💡 Was ist Sansürsüz Lokal AI Stüdyosu?

**Sansürsüz Lokal AI Stüdyosu - DD:YZ** (türkisch für „Unzensiertes lokales KI-Studio“) ist eine vollständig offline laufende, portable und eigenständige (*self-contained*) All-in-one-Zentrale für lokale KI unter Windows, Linux und macOS. Anders als Cloud-Dienste läuft es komplett auf Ihrer eigenen Hardware: ohne Zensur, Inhaltsfilter, Tracking, Abogebühren oder Anmeldezwang.

Es vereint vier zentrale lokale KI-Funktionen in einer einfach bedienbaren Desktop-Oberfläche:

1. 🎨 **Bilderzeugung (Stable Diffusion):** Erzeugen und bearbeiten Sie offline hochwertige, unzensierte Bilder mit Modellgewichten als `.safetensors`, `.gguf` oder `.ckpt`.
2. 💬 **Textchat (LLMs):** Chatten Sie privat und unbegrenzt mit Open-Source-Sprachmodellen (GGUF-Format) auf Basis des offiziellen, schnellen `llama.cpp`.
3. 🎙️ **Sprache zu Text (Whisper STT):** Wandeln Sie Aufnahmen, Mikrofoneingaben und Gespräche mit der integrierten Engine `whisper.cpp` in Text um.
4. 🔊 **Text zu Sprache (Kokoro TTS):** Lassen Sie sich KI-Antworten offline mit natürlicher Stimme vorlesen, mit dem ONNX-Modell `Kokoro-82M`.

---

## <a id="ozellikler"></a> ✨ Wichtigste Funktionen

* 🔒 **100 % offline und privat:** Die gesamte KI-Inferenz läuft auf Ihrer lokalen Hardware. Keine Internetverbindung, Telemetrie, Cloud-Protokolle oder API-Schlüssel nötig.
* 📦 **Keine aufwendige Installation (portabel):** Node.js, Python oder komplexe Pakete müssen nicht systemweit installiert werden. Das Projekt liegt in einem eigenständigen Ordner und läuft sogar vom USB-Stick.
* ⚡ **Automatische Hardwarebeschleunigung:** erkennt Ihr System und aktiviert NVIDIA (CUDA), AMD (ROCm / Vulkan), Intel (Vulkan / OpenVINO NPU) oder Apple Silicon (Metal).
* 📥 **Integrierter Modellmanager:** offene Modelle von Hugging Face mit einem Klick direkt in der App herunterladen und verwalten.
* 📊 **Live-Leistungsmonitor:** CPU-, RAM-, GPU- und VRAM-Auslastung live in der Weboberfläche verfolgen.
* 🖼️ **Lokale Ausgabegalerie:** speichert alle erzeugten Bilder mit Prompt-Parametern und JSON-Metadaten in einer geordneten Galerie.

---

## <a id="guvenlik"></a> 🛡️ Sicherheits- und Update-Hinweis (25. Oktober 2026)

Am 25. Oktober 2026 wurde das Projekt anhand der zwischen dem 21. und 25. Oktober veröffentlichten Sicherheitsmeldungen überprüft. Das portable Node.js wurde auf `v22.23.4 LTS` und `vite` auf `^8.3.3` angehoben, der lokale Server auf `127.0.0.1` beschränkt und gegen Path Traversal geschützt, die Websuche gegen SSRF gehärtet. Die in derselben Woche gemeldeten PHP-Lücken betreffen das Projekt nicht, da es kein PHP enthält. Der vollständige Bericht steht im [türkischen README](README.md#guvenlik).

---

## <a id="mimari"></a> 🏗️ Arbeitsbereiche und Engine-Architektur

Damit weder Arbeitsspeicher (RAM) noch Grafikspeicher (VRAM) unnötig belegt wird, schließen sich Text- und Bild-Engine standardmäßig gegenseitig aus. In der Oberfläche wechseln Sie mit einem Klick zwischen den Arbeitsbereichen:

* **Arbeitsbereich Bilderzeugung:** nutzt die optimierte Engine `stable-diffusion.cpp`. Heruntergeladene Bildmodelle liegen in `app/models/`.
* **Arbeitsbereich Textchat:** nutzt die portable Server-Engine `llama.cpp`. Sprachmodelle (`.gguf`) liegen in `app/llm-models/`.
* **Spracherkennung (Whisper):** nutzt die Engine `whisper.cpp` für Mikrofon oder Audiodateien (`app/speech-models/`).
* **Gesprochene Antworten (Kokoro TTS):** nutzt die Laufzeit `kokoro-js`, um Text in natürliche Sprache umzuwandeln (`app/tts-models/`).

---

## <a id="modeller"></a> 🧠 Unterstützte Modelle

Die App ist für lokale Modelle aus einer einzelnen Datei optimiert, die die integrierten Engines direkt laden können.

### Modelle für die Bilderzeugung

| Modelltyp | Unterstützung | Speicherort | Hinweise |
| :--- | :--- | :--- | :--- |
| **Stable Diffusion 1.5 Checkpoint** | ✅ Voll unterstützt | `app/models/` | Höchste Geschwindigkeit und Kompatibilität. Verwendet `.safetensors`- oder `.ckpt`-Dateien. |
| **SDXL Checkpoint** | ✅ Voll unterstützt | `app/models/` | Hohe Auflösung und Qualität. Benötigt mehr VRAM als SD 1.5. |
| **SD/SDXL-GGUF als Einzeldatei** | ⚠️ Eingeschränkt | `app/models/` | Nur GGUF-Checkpoints, die als eigenständige Einzeldatei gepackt sind. |
| **OpenVINO-Bildmodelle** | ⚡ Intel NPU | `app/openvino-models/` | Nach der Einrichtung der Intel Core Ultra NPU im Model Yöneticisi (Modellmanager) herunterladbar. |
| **CoreML-Bildmodelle** | 🍎 Apple Silicon | `app/models/` | Läuft unter macOS mit Apple Silicon und CoreML-Optimierung. |
| **Flux, Hunyuan, Wan, Z-Image aus mehreren Dateien** | ❌ Nicht unterstützt | - | Komplexe Workflows mit getrennten Diffusions-, VAE- und Text-Encoder-Dateien lassen sich nicht mit einem Klick laden. |
| **LoRA / ControlNet / einzelnes VAE** | ❌ Nicht unterstützt | - | Hilfskomponenten können nicht als eigenständige Modelle gestartet werden. |

#### Einige im Modellmanager empfohlene Bildmodelle:

| Modellname | Dateiname | Architektur | Größe | Empfohlener Einsatz |
| :--- | :--- | :--- | :--- | :--- |
| **Juggernaut XL v9 Lightning** | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | Hochwertige fotorealistische Porträts und Landschaften (schnell, 4-8 Schritte). |
| **DreamShaper XL Lightning** | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | Illustration, digitale Kunst, Fantasy und 3D-Render-Stil. |
| **DreamShaper 8** | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | Schnelle, speicherschonende Allzweck-Erzeugung für GPUs der Einstiegs- und Mittelklasse. |
| **CyberRealistic V8** | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | Leichtes SD-1.5-Modell für realistische Menschen und Umgebungsdetails. |
| **Rev Animated** | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | Bilder im Anime-, Zeichen- und Animationsstil. |

---

### Modelle für Text, Spracherkennung und Sprachausgabe

| Arbeitsbereich | Unterstützte Formate | Speicherort | Hinweise |
| :--- | :--- | :--- | :--- |
| **Textchat (LLM)** | `.gguf` (llama.cpp) | `app/llm-models/` | Alle offenen Sprachmodelle im GGUF-Format: Qwen 2.5, Llama 3, Mistral, Gemma usw. Für Bildverständnis (Vision) kann eine passende `mmproj`-Datei ergänzt werden. |
| **Sprache zu Text (STT)** | whisper.cpp `.bin` | `app/speech-models/` | Whisper-Modelle im GGML-Format (`base`, `small`, `medium` usw.). |
| **Text zu Sprache (TTS)** | Kokoro-`.json` und Gewichte | `app/tts-models/` | Natürliche Sprachausgabe mit der integrierten Kokoro-Laufzeit. Eine türkische Stimme gibt es nicht. |

---

## <a id="yapi"></a> 📁 Ordnerstruktur

```text
SansursuzLokalAIStudyosu-DDYZ/
├── windows.bat                # Windows-Starter (per Doppelklick öffnen)
├── linux.sh                   # Linux-Starter (im Terminal ausführen)
├── mac.sh                     # macOS-Starter (im Terminal ausführen)
├── LICENSE                    # MIT-Open-Source-Lizenz
├── README.md                  # Ausführliche Dokumentation auf Türkisch
├── scripts/
│   ├── setup/                 # Automatische Installationsskripte je Plattform
│   ├── reset/                 # Werkzeuge für Neuinstallation und Zurücksetzen
│   ├── server/                # Lokaler Node.js-Webserver und Prozessverwaltung
│   └── build/                 # Optionale Hilfen zum Kompilieren aus dem Quellcode
└── app/
    ├── frontend/              # Quellcode der Weboberfläche (React + Vite)
    ├── models/                # Bildmodelle (.safetensors, .ckpt)
    ├── llm-models/            # Sprachmodelle (.gguf)
    ├── speech-models/         # Whisper-Sprachmodelle (.bin)
    ├── tts-models/            # Kokoro-Stimmmodelle
    └── outputs/               # Erzeugte Bilder und ihre Parameter
```

---

## <a id="baslarken"></a> 🚀 Erste Schritte (Installation und Start)

Stellen Sie sicher, dass ein moderner Browser (Chrome, Edge, Brave, Firefox usw.) installiert ist, und folgen Sie den Schritten für Ihr Betriebssystem:

### <a id="windows-kurulumu"></a> 🪟 Installation unter Windows

1. **Starten:** Doppelklicken Sie auf `windows.bat`.
   > *Beim ersten Start lädt das Skript die portable Node.js-Umgebung und die passenden GPU-/CPU-Engines automatisch herunter und richtet sie ein.*
2. **Modelle hinzufügen:** Legen Sie heruntergeladene Modelle in die passenden Ordner oder laden Sie sie mit einem Klick im Tab **Model Yöneticisi** (Modellmanager).
3. **Loslegen:** `http://localhost:1420` öffnet sich automatisch im Browser.

---

### <a id="linux-kurulumu"></a> 🐧 Installation unter Linux

#### 1. Normale Installation und Start im Terminal
So installieren Sie das Studio im Terminal unter Ubuntu, Debian, Fedora, Arch, Linux Mint und ähnlichen Distributionen:

1. **Repository klonen:**
   ```bash
   git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
   cd SansursuzLokalAIStudyosu-DDYZ
   ```

2. **Ausführungsrechte vergeben:**
   ```bash
   chmod +x linux.sh scripts/setup/*.sh
   ```

3. **App starten:**
   ```bash
   ./linux.sh
   ```
   > [!NOTE]
   > **Erster Start:** Das Skript installiert die portable Node.js-Umgebung für Linux und die GPU-/CPU-Engines unter `app/` und öffnet den Browser.
   > - **NVIDIA:** Die CUDA-Beschleunigung wird automatisch erkannt oder installiert.
   > - **AMD-Radeon-GPU:** Mit `./linux.sh --max-perf` ergänzen Sie ROCm-Unterstützung.
   > - **Intel Core Ultra NPU:** Für OpenVINO-NPU-Unterstützung verwenden Sie `./linux.sh --setup-openvino`.

4. **Modelle laden:** Laden Sie Modelle mit einem Klick im Tab **Model Yöneticisi** (Modellmanager) oder verschieben Sie eigene Modelle nach `app/models/` bzw. `app/llm-models/`.

#### 2. Installation auf USB-Stick / externer Festplatte (portable Nutzung)
Das Projekt ist **100 % eigenständig (self-contained)** und installiert keine globalen Pakete im Betriebssystem. Alle Engines, Einstellungen und Modelle bleiben im Projektordner (`app/`). So läuft das Studio per Plug-and-play direkt von einem USB-Stick oder einer externen SSD.

* **⚠️ Dateisystem des USB-Sticks (wichtig):**
  * **Kein FAT32 verwenden:** FAT32 unterstützt keine Einzeldateien **über 4 GB**. KI-Modelle sind meist 4-8 GB oder größer, der Download würde also abbrechen.
  * **Empfohlene Formate:** **exFAT** oder **NTFS** für die gemeinsame Nutzung unter Windows und Linux, **ext4** nur für Linux (USB 3.0+ oder externe SSD empfohlen).

* **Schritt für Schritt vom USB-Stick starten:**
  1. Stecken Sie den USB-Stick ein und wechseln Sie im Terminal in sein Verzeichnis:
     ```bash
     cd /media/$USER/USB_DISKINIZIN_ADI/
     ```
  2. Klonen Sie das Projekt direkt auf den USB-Stick:
     ```bash
     git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
     cd SansursuzLokalAIStudyosu-DDYZ
     ```
  3. Starten Sie es:
     ```bash
     bash linux.sh
     ```
     > [!TIP]
     > **Bei fehlender Berechtigung:** Manche Linux-Distributionen binden externe USB-Laufwerke aus Sicherheitsgründen mit dem Flag `noexec` ein. Wird `./linux.sh` abgelehnt, starten Sie mit `bash linux.sh`.

---

### <a id="macos-kurulumu"></a> 🍏 Installation unter macOS

1. **Ausführungsrechte vergeben:** Öffnen Sie das Terminal und führen Sie im Projektordner aus:
   ```bash
   chmod +x mac.sh
   ```
2. **Starten:**
   ```bash
   ./mac.sh
   ```
   > Die vorkompilierte macOS-Engine ist für **Apple Silicon (M1, M2, M3, M4 oder neuer)** optimiert und nutzt die GPU-Beschleunigung **Metal**.
3. **Loslegen:** Öffnen Sie `http://localhost:1420` im Browser.

---

## <a id="donanim"></a> 🖥️ Hardware-Kompatibilität und Beschleunigung

### Hardware-Unterstützung unter Windows

| Grafikkarte / Hardware | Verwendete Technik | Beschleunigung | Hinweise |
| :--- | :--- | :--- | :--- |
| **NVIDIA RTX / GTX** | CUDA | 🟢 Native Hardware | Höchste Leistung mit CUDA-12-Optimierungen (`sd-cuda.exe`). |
| **AMD Radeon** | Vulkan | 🟢 Native Hardware | Hohe Leistung durch Beschleunigung über die Vulkan-API (`sd-vulkan.exe`). |
| **Intel Arc / Iris Xe** | Vulkan | 🟢 Native Hardware | Für Intel-GPUs wird Vulkan-Beschleunigung verwendet. |
| **Integrierte Grafik / nur CPU** | CPU | 🟡 CPU-Modus | Läuft ohne Hardwarebeschleunigung auf den CPU-Kernen (langsamer). |

### Hardware-Unterstützung unter Linux

| Grafikkarte / Hardware | Haupt-Engine | Ersatz-Engine | Hinweise |
| :--- | :--- | :--- | :--- |
| **NVIDIA** | CUDA / Vulkan | Vulkan / CPU | NVIDIA-Karten werden automatisch erkannt. Installiert die fertige CUDA-Binärdatei oder kompiliert sie aus dem Quellcode. |
| **AMD Radeon** | ROCm | Vulkan | Bietet die höchste AMD-Leistung, wenn die ROCm-Treiber installiert sind. |
| **Intel Arc / integriert** | Vulkan | CPU | Herstellerübergreifende Unterstützung über die Vulkan-API. |
| **Intel Core Ultra NPU** | OpenVINO NPU | CPU | Erfordert den Intel-NPU-Treiber für Linux, Kernel 6.6+ und `./linux.sh --setup-openvino`. |
| **Nur CPU** | CPU | - | Läuft auf jedem System auf dem Prozessor. |

### Hardware-Unterstützung unter macOS

| Hardware-Architektur | Hauptbeschleunigung | Hinweise |
| :--- | :--- | :--- |
| **Apple Silicon (M1 - M4)** | Metal GPU / Neural Engine | Hervorragende Speicher- und GPU-Effizienz mit der offiziellen ARM64-Engine. |

---

## <a id="sss"></a> ❓ Fehlerbehebung und häufige Fragen

* **Umgebung zurücksetzen und reparieren:**  
  Wurde eine Komponente unvollständig geladen oder möchten Sie die Umgebung bereinigen, führen Sie `scripts/reset/reset.ps1` (Windows) oder `scripts/reset/reset.sh` (Linux/macOS) aus. Modelle und erzeugte Bilder werden dabei **nicht** gelöscht, nur Engines und Cache werden erneuert.

* **Linux-Fehler `GLIBC_2.38 not found`:**  
  Die vorkompilierten Linux-Engines benötigen moderne Bibliotheken `glibc 2.38+` (Ubuntu 24.04, Fedora 40+, Mint 22 usw.). Bei einer älteren Distribution aktualisieren Sie das Betriebssystem oder kompilieren die Engines selbst.

* **Portkonflikt (Port bereits belegt):**  
  Die Weboberfläche nutzt standardmäßig Port `1420`. Ist er belegt, sucht die App automatisch den nächsten freien Port.

* **Auswahl bei zwei GPUs / integrierter Grafik unter Linux:**  
  Auf Linux-Laptops mit zwei Grafikkarten erzwingen Sie die dedizierte Karte für die Vulkan-Engine so:  
  `SD_VULKAN_DEVICE=vulkan1 ./linux.sh`

* **Windows-Fehler `0xC0000135` (fehlende DLL):**  
  Auf dem System fehlt der nötige Grafiktreiber oder die Vulkan-/CUDA-Laufzeit. Aktualisieren Sie den Grafiktreiber (NVIDIA Game Ready / AMD Adrenalin).

---

## <a id="derleme"></a> 🛠️ Aus dem Quellcode kompilieren (für Fortgeschrittene)

Mit einer älteren Linux-Distribution oder spezieller Hardware können Sie die Backend-Engines auf dem eigenen System selbst kompilieren:

### Voraussetzungen
* `git`, `cmake`, `make` (oder `ninja`) und ein moderner C++17-Compiler (`g++` / `clang++`).
* **Für CUDA:** NVIDIA CUDA Toolkit (`nvcc`).
* **Für Vulkan:** Vulkan SDK und das Paket `glslc`.

### Schritte:
```bash
# 1. Quell-Repository klonen
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. Passend zur Hardware konfigurieren (eine Variante wählen):
# CUDA (NVIDIA):
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan (AMD / Intel):
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal:
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. Kompilieren
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. Erzeugte Binärdateien in den passenden Projektordner kopieren
cp bin/sd* /yol/SansursuzLokalAIStudyosu-DDYZ/app/backend/linux/vulkan/sd-vulkan
```

---

## <a id="lisans"></a> 📜 Lizenz

Dieses Projekt steht unter der **[MIT-Lizenz](LICENSE)**. Die verwendeten Projekte `stable-diffusion.cpp` und `llama.cpp` haben eigene Open-Source-Lizenzen (MIT). Für heruntergeladene KI-Modelle gelten deren eigene Nutzungsbedingungen.

---

## <a id="tesekkur"></a> 🤝 Dank und Quellen

Dieses Projekt ist eine überarbeitete (refactored), ins Türkische übersetzte und um neue Funktionen erweiterte Version des Originalprojekts **[Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)** von [techjarves](https://github.com/techjarves). Wir danken **techjarves** für diesen wertvollen Beitrag zur Open-Source-Welt.

* **Originalprojekt:** [techjarves/Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)
* **Diese Version:** türkische Oberfläche, optimierte Modell-Downloads, bessere Modellverwaltung mit einem Klick und Unterstützung weiterer Plattformen.

---

## <a id="iletisim"></a> 📢 Kontakt und Community

* 📺 **Unser YouTube-Kanal:** [Derine Dalıyoruz: Yapay Zeka (DD:YZ)](https://www.youtube.com/@derinedaliyoruzyapayzeka)
* 📧 **E-Mail:** [divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)

Wenn Ihnen das Projekt gefällt, unterstützen Sie uns mit einem **⭐ Stern** auf GitHub und einem Abo unseres YouTube-Kanals!
