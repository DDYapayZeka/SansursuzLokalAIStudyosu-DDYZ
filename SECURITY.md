# Güvenlik Politikası / Security Policy

> 🇹🇷 [Türkçe](#türkçe) | 🇬🇧 [English](#english)

---

## Türkçe

**Sansürsüz Lokal AI Stüdyosu - DD:YZ** projesinde kullanıcı gizliliği ve yerel çalışma güvenliği en yüksek önceliğimizdir.

### Desteklenen Sürümler

Güvenlik güncellemeleri yalnızca en güncel `main` dalı ve yamalı çalışma zamanı bileşenleri için sağlanır:

| Sürüm / Dal | Destek Durumu |
| :--- | :---: |
| `main` (en güncel sürüm, Node.js v22.23.4 LTS+) | ✅ Destekleniyor |
| Eski / yamalanmamış sürümler | ❌ Desteklenmiyor |

### Güvenlik Açığı Nasıl Bildirilir?

Bir güvenlik açığı tespit ederseniz, lütfen **herkese açık bir GitHub Issue veya Pull Request AÇMAYIN**. Bunun yerine aşağıdaki özel bildirim kanallarından birini kullanın:

1. **GitHub Private Vulnerability Reporting (Önerilen):**  
   Deponun **Security → Advisories → Report a vulnerability** sayfası üzerinden doğrudan gizli bildirim oluşturabilirsiniz:  
   `https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ/security/advisories/new`
2. **E-posta ile Bildirim:**  
   **[divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)** adresine konu satırına `[SECURITY]` ekleyerek ulaşabilirsiniz.

### Bildiriminizde Neler Yer Almalı?

* Açığın türü (ör. komut enjeksiyonu, yol geçişi / path traversal, yerel sunucu erişim kontrolü, paket/çalışma zamanı zafiyeti vb.)
* Etkilenen dosya, betik (`windows.bat`, `linux.sh`, `mac.sh`, `scripts/server/...`) veya bileşen
* Açığı yeniden oluşturmak için adım adım talimatlar veya kavram kanıtı (*PoC*)
* Olası etki ve varsa önerilen çözüm

### Yanıt Süreci

* Bildiriminiz genellikle **48 saat** içinde teyit edilir.
* Doğrulama, etki analizi ve düzeltme süreci boyunca bilgilendirilirsiniz.
* Yama yayımlandıktan sonra (isterseniz isminizle atıf yapılarak) kamuya duyurulur.

---

## English

User privacy and local runtime security are top priorities for **Uncensored Local AI Studio - DD:YZ** (*Sansürsüz Lokal AI Stüdyosu - DD:YZ*).

### Supported Versions

Security patches are provided only for the latest `main` branch and updated bundled runtimes:

| Version / Branch | Supported |
| :--- | :---: |
| `main` (latest, with patched Node.js v22.23.4 LTS+) | ✅ Supported |
| Older / unpatched snapshots | ❌ Not Supported |

### Reporting a Vulnerability

If you discover a security vulnerability, please **DO NOT open a public GitHub Issue or Pull Request**. Instead, report it privately through one of the following channels:

1. **GitHub Private Vulnerability Reporting (Recommended):**  
   Submit a private advisory via **Security → Advisories → Report a vulnerability**:  
   `https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ/security/advisories/new`
2. **Email:**  
   Send details to **[divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)** with `[SECURITY]` in the subject line.

### What to Include

* Type of vulnerability (e.g., command injection, path traversal, local server binding/CORS exposure, vulnerable bundled runtime)
* Affected file(s), launcher scripts (`windows.bat`, `linux.sh`, `mac.sh`, `scripts/server/...`), or component
* Step-by-step reproduction instructions or a minimal proof of concept (PoC)
* Potential impact and any suggested mitigation

### Response Timeline

* We aim to acknowledge receipt of your report within **48 hours**.
* We will keep you updated while we investigate, reproduce, and develop a fix.
* Once a fix is released, we will coordinate public disclosure and credit you if desired.
