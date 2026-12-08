# Katkıda Bulunma Rehberi / Contributing Guide

> 🇹🇷 [Türkçe](#türkçe) | 🇬🇧 [English](#english)

---

## Türkçe

**Sansürsüz Lokal AI Stüdyosu - DD:YZ** projesine katkıda bulunmak istediğiniz için teşekkürler! Hata bildirimleri, dokümantasyon iyileştirmeleri, çeviri düzeltmeleri, platform uyumluluk yamaları ve yeni özellik katkılarının tamamı değerlidir.

Başlamadan önce lütfen [Davranış Kurallarımızı (CODE_OF_CONDUCT.md)](CODE_OF_CONDUCT.md) okuyun.

### 1. Temel Proje İlkeleri

Yapacağınız katkıların şu temel ilkelere uygun olmasına özen gösterin:

* **%100 Çevrimdışı ve Gizli:** Uygulama çalışma zamanında telemetri, analiz veya harici bulut bağımlılığı eklemeyin.
* **Taşınabilirlik (Portable):** Kullanıcının sistemine global Python, Node.js veya benzeri araçlar kurmasını zorunlu kılmayın; proje kendi klasörü içinde bağımsız çalışabilmelidir.
* **Çoklu Platform Desteği:** Değişikliklerin **Windows (`windows.bat`)**, **Linux (`linux.sh`)** ve **macOS (`mac.sh`)** başlatıcıları ile uyumlu kalmasına dikkat edin.
* **Büyük Dosyaları Commit Etmeyin:** İndirilen yapay zeka modelleri (`.safetensors`, `.gguf`, `.ckpt`, `.onnx`), `app/tools/` altındaki ikili çalışma zamanları veya kişisel çıktılar repoya eklenmemelidir.

### 2. Hata Bildirme ve Özellik İsteme

* **Hata Bildirimi:** Yeni bir Issue açmadan önce mevcut Issue'larda benzer bir kayıt olup olmadığını kontrol edin. Hata bildirirken `.github/ISSUE_TEMPLATE/bug_report.yml` şablonunu kullanarak işletim sisteminizi, ekran kartınızı (GPU/VRAM), kullandığınız modeli ve terminal hata çıktısını paylaşın.
* **Özellik İsteği:** Büyük bir mimari değişiklik veya yeni özellik geliştirmeye başlamadan önce bir Özellik İsteği (*Feature Request*) Issue'su açarak tasarım üzerinde mutabık kalmanız zaman kazandırır.
* **Güvenlik Açıkları:** Güvenlik açıklarını **herkese açık Issue olarak bildirmeyin**. Lütfen [SECURITY.md](SECURITY.md) dosyasındaki özel bildirim adımlarını izleyin.

### 3. Geliştirme Ortamı ve Test

```bash
# 1. Repoyu kendi hesabınıza fork edin ve klonlayın
git clone https://github.com/<kullanici-adiniz>/SansursuzLokalAIStudyosu-DDYZ.git
cd SansursuzLokalAIStudyosu-DDYZ

# 2. Yeni bir branch (dal) oluşturun
git checkout -b fix/kisa-aciklama   # veya feat/yeni-ozellik

# 3. Uygulamayı platformunuza göre başlatıp test edin
# Windows:
windows.bat
# Linux:
./linux.sh
# macOS:
./mac.sh
```

* Çalışma zamanı önbelleğini sıfırlayıp temiz kurulum testi yapmak için `scripts/reset/reset.ps1` (Windows) veya `scripts/reset/reset.sh` (Linux/macOS) betiklerini kullanabilirsiniz.
* Mevcut test betiklerini (`scripts/tests/`) çalıştırdığınızdan ve yeni eklediğiniz mantık için mümkünse test eklediğinizden emin olun.

### 4. Pull Request (PR) Süreci

1. Değişikliklerinizi mantıklı ve anlaşılır commit'ler halinde toplayın.
2. PR'ınızı `main` dalına hedefleyin ve otomatik açılan Pull Request şablonunu eksiksiz doldurun.
3. Arayüz (`app/frontend/`) değişikliklerinde mümkünse öncesi/sonrası ekran görüntüsü ekleyin.
4. İlgili Issue varsa açıklamaya `Closes #<issue-no>` şeklinde bağlayın.

---

## English

Thank you for your interest in contributing to **Uncensored Local AI Studio - DD:YZ** (*Sansürsüz Lokal AI Stüdyosu - DD:YZ*)! Bug reports, documentation improvements, localization fixes, cross-platform patches, and new feature PRs are all welcome.

Before participating, please review our [Code of Conduct](CODE_OF_CONDUCT.md).

### 1. Core Project Principles

Please ensure all contributions align with these core principles:

* **100% Offline & Private:** Do not introduce telemetry, analytics, tracking, or mandatory cloud dependencies.
* **Self-Contained & Portable:** Avoid requiring global system-wide installations of Node.js, Python, or external packages. The studio should remain portable inside its own directory.
* **Cross-Platform Compatibility:** Keep changes compatible with **Windows (`windows.bat`)**, **Linux (`linux.sh`)**, and **macOS (`mac.sh`)**.
* **No Large Binaries or Models in Git:** Never commit downloaded AI models (`.safetensors`, `.gguf`, `.ckpt`, `.onnx`), downloaded runtimes under `app/tools/`, or generated user media.

### 2. Reporting Bugs & Requesting Features

* **Bug Reports:** Search existing issues first. Use the Bug Report form and include your OS, GPU/VRAM, acceleration backend (CUDA, Vulkan, Metal, OpenVINO, CPU), model name, and full terminal logs.
* **Feature Requests:** For significant features or architectural changes, please open a Feature Request issue first so we can discuss the approach before you invest time implementing it.
* **Security Vulnerabilities:** **Do not open public issues** for security vulnerabilities. Please follow the private disclosure process in [SECURITY.md](SECURITY.md).

### 3. Local Development & Testing

```bash
# 1. Fork the repository and clone your fork
git clone https://github.com/<your-username>/SansursuzLokalAIStudyosu-DDYZ.git
cd SansursuzLokalAIStudyosu-DDYZ

# 2. Create a descriptive feature or fix branch
git checkout -b fix/short-description   # or feat/feature-name

# 3. Launch and test on your platform
# Windows:
windows.bat
# Linux:
./linux.sh
# macOS:
./mac.sh
```

* To test clean runtime bootstrapping without deleting models/outputs, you can use `scripts/reset/reset.ps1` (Windows) or `scripts/reset/reset.sh` (Linux/macOS).
* Run any relevant scripts under `scripts/tests/` and verify your changes across the affected backends or UI views.

### 4. Pull Request Process

1. Keep commits focused, clean, and well-described.
2. Open your Pull Request against the `main` branch and fill out the Pull Request template completely.
3. For UI changes (`app/frontend/`), include before/after screenshots or a short clip when helpful.
4. Link related issues using `Closes #<issue-number>` in the PR description.
