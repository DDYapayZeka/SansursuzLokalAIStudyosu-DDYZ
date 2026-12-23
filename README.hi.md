[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · **हिन्दी** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Sansürsüz Lokal AI Stüdyosu - DD:YZ

<p align="center">
  <img src="logo.png" alt="Sansürsüz Lokal AI Stüdyosu - DD:YZ logo" width="180" />
</p>

<p align="center">
  <strong>Windows, Linux और macOS के लिए पूरी तरह पोर्टेबल और 100% लोकल AI स्टूडियो, जिसे अलग से इंस्टॉल करने की ज़रूरत नहीं: Stable Diffusion (इमेज बनाना), LLM (AI चैट), Whisper (आवाज़ से टेक्स्ट) और Kokoro (टेक्स्ट से आवाज़)। NVIDIA/AMD/Intel GPU और Apple Silicon एक्सेलरेशन के साथ चलता है।</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge&logo=offline" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://youtu.be/iykgwvycFio">📺 इंस्टॉलेशन और परिचय वीडियो देखें (DD:YZ चैनल, तुर्की में)</a>
</p>

> ℹ️ ऐप का इंटरफ़ेस तुर्की भाषा में है। नीचे मेनू के नाम तुर्की में दिए गए हैं और उनका अर्थ कोष्ठक में है।

> [!IMPORTANT]
> ### ⚠️ पहले डाउनलोड कर चुके लोगों के लिए तुरंत अपडेट (25 अक्टूबर 2026)
> **अगर आपने प्रोजेक्ट 25 अक्टूबर 2026 के बाद डाउनलोड किया है, तो इस हिस्से को छोड़ दें; आपके पास पहले से सबसे नया, पैच किया हुआ वर्शन है।**
>
> अगर आपने इसे **25 अक्टूबर 2026 से पहले** डाउनलोड किया था, तो Node.js (CVE-2026-111497, CVE-2026-105482 आदि) और सर्वर के सुरक्षा पैच पाने के लिए ये **3 आसान चरण** काफ़ी हैं *(आपके AI मॉडल और आउटपुट नहीं मिटेंगे)*:
>
> 1. **फ़ाइलें अपडेट करें:** `git pull` चलाएँ या GitHub से नया कोड डाउनलोड करके अपने मौजूदा फ़ोल्डर के ऊपर कॉपी करें।
> 2. **पुराना Node.js फ़ोल्डर मिटाएँ:**
>    * **Windows:** `app/tools/node-win` फ़ोल्डर मिटाएँ।
>    * **Linux:** `app/tools/node-linux` फ़ोल्डर मिटाएँ।
>    * **macOS:** `app/tools/node-mac` फ़ोल्डर मिटाएँ।
> 3. **प्रोजेक्ट शुरू करें:** `windows.bat` (या `linux.sh` / `mac.sh`) चलाएँ। सिस्टम ग़ायब फ़ोल्डर पहचानकर पैच किया हुआ **Node.js v22.23.4 LTS** अपने-आप डाउनलोड कर लेगा।

---

## 📑 विषय-सूची

* [Sansürsüz Lokal AI Stüdyosu क्या है?](#nedir)
* [मुख्य विशेषताएँ](#ozellikler)
* [सुरक्षा और अपडेट सूचना (25 अक्टूबर 2026)](#guvenlik)
* [वर्कस्पेस और इंजन की संरचना](#mimari)
* [समर्थित मॉडल](#modeller)
* [फ़ोल्डर की संरचना](#yapi)
* [शुरुआत (इंस्टॉल करना और चलाना)](#baslarken)
  * [Windows पर इंस्टॉलेशन](#windows-kurulumu)
  * [Linux पर इंस्टॉलेशन](#linux-kurulumu)
  * [macOS पर इंस्टॉलेशन](#macos-kurulumu)
* [हार्डवेयर अनुकूलता और एक्सेलरेशन](#donanim)
* [समस्या समाधान और आम सवाल](#sss)
* [सोर्स से बिल्ड करना (एडवांस्ड)](#derleme)
* [लाइसेंस](#lisans)
* [आभार](#tesekkur)
* [संपर्क और कम्युनिटी](#iletisim)

---

## <a id="nedir"></a> 💡 Sansürsüz Lokal AI Stüdyosu क्या है?

**Sansürsüz Lokal AI Stüdyosu - DD:YZ** (तुर्की में अर्थ: "बिना सेंसर वाला लोकल AI स्टूडियो") Windows, Linux और macOS के लिए पूरी तरह ऑफ़लाइन, पोर्टेबल और आत्मनिर्भर (*self-contained*) ऑल-इन-वन लोकल AI केंद्र है। क्लाउड सेवाओं के उलट, यह पूरी तरह आपके अपने हार्डवेयर पर चलता है: न सेंसर, न कंटेंट फ़िल्टर, न ट्रैकिंग, न सब्सक्रिप्शन शुल्क, न अनिवार्य लॉगिन।

यह चार मुख्य लोकल AI सुविधाओं को एक ही आसान डेस्कटॉप इंटरफ़ेस में लाता है:

1. 🎨 **इमेज बनाना (Stable Diffusion):** `.safetensors`, `.gguf` या `.ckpt` मॉडल से ऑफ़लाइन, ऊँची गुणवत्ता वाली और बिना सेंसर की इमेज बनाएँ और एडिट करें।
2. 💬 **टेक्स्ट चैट (LLM):** आधिकारिक और तेज़ `llama.cpp` की मदद से ओपन सोर्स लैंग्वेज मॉडल (GGUF फ़ॉर्मैट) के साथ पूरी तरह निजी और असीमित चैट करें।
3. 🎙️ **आवाज़ से टेक्स्ट (Whisper STT):** बिल्ट-इन `whisper.cpp` इंजन से रिकॉर्डिंग, माइक्रोफ़ोन और बातचीत को टेक्स्ट में बदलें।
4. 🔊 **टेक्स्ट से आवाज़ (Kokoro TTS):** `Kokoro-82M` ONNX मॉडल से AI के जवाब ऑफ़लाइन, स्वाभाविक आवाज़ में सुनें।

---

## <a id="ozellikler"></a> ✨ मुख्य विशेषताएँ

* 🔒 **100% ऑफ़लाइन और निजी:** सारी AI प्रोसेसिंग आपके लोकल हार्डवेयर पर होती है। इंटरनेट, टेलीमेट्री, क्लाउड लॉग या API key की ज़रूरत नहीं।
* 📦 **इंस्टॉल करने का झंझट नहीं (पोर्टेबल):** Node.js, Python या जटिल पैकेज सिस्टम में इंस्टॉल नहीं करने पड़ते। प्रोजेक्ट एक स्वतंत्र फ़ोल्डर में रहता है और USB से भी चल सकता है।
* ⚡ **अपने-आप हार्डवेयर एक्सेलरेशन:** आपके सिस्टम को पहचानकर NVIDIA (CUDA), AMD (ROCm / Vulkan), Intel (Vulkan / OpenVINO NPU) या Apple Silicon (Metal) एक्सेलरेशन चालू करता है।
* 📥 **बिल्ट-इन मॉडल मैनेजर:** Hugging Face के ओपन मॉडल सीधे ऐप के अंदर एक क्लिक में डाउनलोड और मैनेज करें।
* 📊 **लाइव परफ़ॉर्मेंस मॉनिटर:** वेब इंटरफ़ेस में CPU, RAM, GPU और VRAM का इस्तेमाल लाइव देखें।
* 🖼️ **लोकल आउटपुट गैलरी:** बनी हुई सभी इमेज, प्रॉम्प्ट पैरामीटर और JSON मेटाडेटा को एक व्यवस्थित गैलरी में रखता है।

---

## <a id="guvenlik"></a> 🛡️ सुरक्षा और अपडेट सूचना (25 अक्टूबर 2026)

25 अक्टूबर 2026 को प्रोजेक्ट की जाँच 21 से 25 अक्टूबर के बीच प्रकाशित सुरक्षा बुलेटिनों के आधार पर की गई। पोर्टेबल Node.js को `v22.23.4 LTS` और `vite` को `^8.3.3` पर अपडेट किया गया, लोकल सर्वर को `127.0.0.1` तक सीमित करके path traversal से सुरक्षित किया गया, और वेब सर्च मॉड्यूल को SSRF के ख़िलाफ़ मज़बूत किया गया। उसी हफ़्ते घोषित PHP की कमज़ोरियाँ इस प्रोजेक्ट पर असर नहीं डालतीं, क्योंकि इसमें PHP है ही नहीं। पूरी रिपोर्ट [तुर्की README](README.md#guvenlik) में है।

---

## <a id="mimari"></a> 🏗️ वर्कस्पेस और इंजन की संरचना

RAM या ग्राफ़िक्स मेमोरी (VRAM) बेकार ख़र्च न हो, इसलिए टेक्स्ट और इमेज इंजन डिफ़ॉल्ट रूप से एक साथ नहीं चलते। इंटरफ़ेस में एक क्लिक से वर्कस्पेस बदल सकते हैं:

* **इमेज बनाने का वर्कस्पेस:** अनुकूलित `stable-diffusion.cpp` इंजन इस्तेमाल करता है। इमेज मॉडल `app/models/` में रहते हैं।
* **टेक्स्ट चैट वर्कस्पेस:** पोर्टेबल `llama.cpp` सर्वर इंजन इस्तेमाल करता है। लैंग्वेज मॉडल (`.gguf`) `app/llm-models/` में रहते हैं।
* **आवाज़ पहचान (Whisper):** माइक्रोफ़ोन या ऑडियो फ़ाइलों के लिए `whisper.cpp` इंजन इस्तेमाल करता है (`app/speech-models/`)।
* **बोलकर जवाब (Kokoro TTS):** टेक्स्ट को स्वाभाविक आवाज़ में बदलने के लिए `kokoro-js` रनटाइम इस्तेमाल करता है (`app/tts-models/`)।

---

## <a id="modeller"></a> 🧠 समर्थित मॉडल

ऐप उन सिंगल-फ़ाइल लोकल मॉडल के लिए अनुकूलित है जिन्हें बिल्ट-इन इंजन सीधे लोड कर सकते हैं।

### इमेज बनाने वाले मॉडल

| मॉडल का प्रकार | समर्थन | फ़ाइल की जगह | टिप्पणी |
| :--- | :--- | :--- | :--- |
| **Stable Diffusion 1.5 Checkpoint** | ✅ पूरा समर्थन | `app/models/` | सबसे ज़्यादा गति और अनुकूलता। `.safetensors` या `.ckpt` फ़ाइलें इस्तेमाल होती हैं। |
| **SDXL Checkpoint** | ✅ पूरा समर्थन | `app/models/` | ऊँचा रिज़ॉल्यूशन और गुणवत्ता। SD 1.5 से ज़्यादा VRAM चाहिए। |
| **सिंगल-फ़ाइल SD/SDXL GGUF** | ⚠️ सीमित | `app/models/` | केवल एक ही स्वतंत्र फ़ाइल में पैक किए गए GGUF checkpoint समर्थित हैं। |
| **OpenVINO इमेज मॉडल** | ⚡ Intel NPU | `app/openvino-models/` | Intel Core Ultra NPU सेटअप के बाद Model Yöneticisi (मॉडल मैनेजर) से डाउनलोड किए जा सकते हैं। |
| **CoreML इमेज मॉडल** | 🍎 Apple Silicon | `app/models/` | macOS पर Apple Silicon और CoreML ऑप्टिमाइज़ेशन के साथ चलता है। |
| **कई फ़ाइलों वाले Flux, Hunyuan, Wan, Z-Image** | ❌ समर्थित नहीं | - | अलग-अलग diffusion, VAE और text-encoder फ़ाइलें माँगने वाले जटिल workflow एक क्लिक में लोड नहीं हो सकते। |
| **LoRA / ControlNet / अकेला VAE** | ❌ समर्थित नहीं | - | सहायक हिस्से स्वतंत्र मॉडल के रूप में शुरू नहीं किए जा सकते। |

#### मॉडल मैनेजर में सुझाए गए कुछ इमेज मॉडल:

| मॉडल का नाम | फ़ाइल का नाम | आर्किटेक्चर | आकार | सुझाया गया इस्तेमाल |
| :--- | :--- | :--- | :--- | :--- |
| **Juggernaut XL v9 Lightning** | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | ऊँची गुणवत्ता वाले, फ़ोटो जैसे पोर्ट्रेट और प्राकृतिक दृश्य (तेज़, 4-8 स्टेप)। |
| **DreamShaper XL Lightning** | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | इलस्ट्रेशन, डिजिटल आर्ट, फ़ैंटेसी और 3D रेंडर शैली के आउटपुट। |
| **DreamShaper 8** | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | शुरुआती और मध्यम स्तर के GPU के लिए तेज़ और कम मेमोरी वाला सामान्य मॉडल। |
| **CyberRealistic V8** | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | असली जैसे इंसानों और माहौल के लिए हल्का SD 1.5 मॉडल। |
| **Rev Animated** | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | एनीमे, स्टाइल वाली ड्रॉइंग और एनिमेशन शैली की इमेज। |

---

### टेक्स्ट, आवाज़ पहचान और आवाज़ बनाने के मॉडल

| वर्कस्पेस | समर्थित फ़ॉर्मैट | फ़ाइल की जगह | टिप्पणी |
| :--- | :--- | :--- | :--- |
| **टेक्स्ट चैट (LLM)** | `.gguf` (llama.cpp) | `app/llm-models/` | GGUF फ़ॉर्मैट के सभी ओपन लैंग्वेज मॉडल: Qwen 2.5, Llama 3, Mistral, Gemma आदि। इमेज समझने (Vision) के लिए मेल खाती `mmproj` फ़ाइल भी जोड़ी जा सकती है। |
| **आवाज़ से टेक्स्ट (STT)** | whisper.cpp `.bin` | `app/speech-models/` | GGML फ़ॉर्मैट के Whisper मॉडल (`base`, `small`, `medium` आदि)। |
| **टेक्स्ट से आवाज़ (TTS)** | Kokoro `.json` और weights | `app/tts-models/` | बिल्ट-इन Kokoro रनटाइम के साथ स्वाभाविक आवाज़। इसमें तुर्की आवाज़ नहीं है। |

---

## <a id="yapi"></a> 📁 फ़ोल्डर की संरचना

```text
SansursuzLokalAIStudyosu-DDYZ/
├── windows.bat                # Windows लॉन्चर (डबल-क्लिक करके खोलें)
├── linux.sh                   # Linux लॉन्चर (टर्मिनल से चलाएँ)
├── mac.sh                     # macOS लॉन्चर (टर्मिनल से चलाएँ)
├── LICENSE                    # MIT ओपन सोर्स लाइसेंस
├── README.md                  # तुर्की में विस्तृत दस्तावेज़
├── scripts/
│   ├── setup/                 # हर प्लेटफ़ॉर्म के लिए ऑटोमैटिक इंस्टॉल स्क्रिप्ट
│   ├── reset/                 # नए सिरे से इंस्टॉल और रीसेट करने के टूल
│   ├── server/                # Node.js लोकल वेब सर्वर और प्रोसेस मैनेजर
│   └── build/                 # सोर्स से बिल्ड करने के वैकल्पिक टूल
└── app/
    ├── frontend/              # वेब इंटरफ़ेस का सोर्स कोड (React + Vite)
    ├── models/                # इमेज मॉडल (.safetensors, .ckpt)
    ├── llm-models/            # लैंग्वेज मॉडल (.gguf)
    ├── speech-models/         # Whisper आवाज़ मॉडल (.bin)
    ├── tts-models/            # Kokoro आवाज़ बनाने के मॉडल
    └── outputs/               # बनी हुई इमेज और उनके पैरामीटर
```

---

## <a id="baslarken"></a> 🚀 शुरुआत (इंस्टॉल करना और चलाना)

पक्का करें कि कंप्यूटर पर आधुनिक ब्राउज़र (Chrome, Edge, Brave, Firefox आदि) इंस्टॉल है, फिर अपने ऑपरेटिंग सिस्टम के चरण अपनाएँ:

### <a id="windows-kurulumu"></a> 🪟 Windows पर इंस्टॉलेशन

1. **शुरू करें:** `windows.bat` पर डबल-क्लिक करें।
   > *पहली बार चलाने पर स्क्रिप्ट पोर्टेबल Node.js एनवायरनमेंट और आपके सिस्टम के अनुसार GPU/CPU इंजन अपने-आप डाउनलोड करके सेट करती है।*
2. **मॉडल जोड़ें:** डाउनलोड किए गए मॉडल सही फ़ोल्डर में रखें या इंटरफ़ेस के **Model Yöneticisi** (मॉडल मैनेजर) टैब से एक क्लिक में डाउनलोड करें।
3. **इस्तेमाल शुरू करें:** ब्राउज़र में `http://localhost:1420` अपने-आप खुल जाएगा।

---

### <a id="linux-kurulumu"></a> 🐧 Linux पर इंस्टॉलेशन

#### 1. टर्मिनल से सामान्य इंस्टॉलेशन और शुरुआत
Ubuntu, Debian, Fedora, Arch, Linux Mint जैसे डिस्ट्रीब्यूशन पर टर्मिनल से इंस्टॉल करने के लिए:

1. **रिपॉज़िटरी क्लोन करें:**
   ```bash
   git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
   cd SansursuzLokalAIStudyosu-DDYZ
   ```

2. **चलाने की अनुमति दें:**
   ```bash
   chmod +x linux.sh scripts/setup/*.sh
   ```

3. **ऐप शुरू करें:**
   ```bash
   ./linux.sh
   ```
   > [!NOTE]
   > **पहली बार चलाना:** स्क्रिप्ट Linux का पोर्टेबल Node.js एनवायरनमेंट और GPU/CPU इंजन `app/` फ़ोल्डर में अपने-आप इंस्टॉल करके ब्राउज़र खोलती है।
   > - **NVIDIA उपयोगकर्ता:** CUDA एक्सेलरेशन अपने-आप पहचाना या इंस्टॉल किया जाता है।
   > - **AMD Radeon GPU:** ROCm समर्थन जोड़ने के लिए `./linux.sh --max-perf` चलाएँ।
   > - **Intel Core Ultra NPU:** OpenVINO NPU समर्थन के लिए `./linux.sh --setup-openvino` इस्तेमाल करें।

4. **मॉडल लोड करें:** **Model Yöneticisi** (मॉडल मैनेजर) टैब से एक क्लिक में मॉडल डाउनलोड करें या अपने मॉडल `app/models/` या `app/llm-models/` में ले जाएँ।

#### 2. USB / एक्सटर्नल ड्राइव पर इंस्टॉलेशन (पोर्टेबल इस्तेमाल)
यह प्रोजेक्ट **100% आत्मनिर्भर (self-contained)** है और ऑपरेटिंग सिस्टम में कोई ग्लोबल पैकेज इंस्टॉल नहीं करता। सभी इंजन, सेटिंग्स और मॉडल प्रोजेक्ट के अपने फ़ोल्डर (`app/`) में रहते हैं, इसलिए स्टूडियो को सीधे USB या एक्सटर्नल SSD से चलाया जा सकता है।

* **⚠️ USB फ़ाइल सिस्टम फ़ॉर्मैट (ज़रूरी):**
  * **FAT32 इस्तेमाल न करें:** FAT32 एक ही फ़ाइल में **4 GB से बड़ी** फ़ाइलें नहीं रख सकता। AI मॉडल आमतौर पर 4-8 GB या उससे बड़े होते हैं, इसलिए डाउनलोड बीच में रुक जाएगा।
  * **सुझाए गए फ़ॉर्मैट:** Windows और Linux दोनों पर इस्तेमाल के लिए **exFAT** या **NTFS**, केवल Linux के लिए **ext4** (USB 3.0+ या एक्सटर्नल SSD बेहतर है)।

* **USB से चलाने के चरण:**
  1. USB लगाएँ और टर्मिनल में उसके फ़ोल्डर पर जाएँ:
     ```bash
     cd /media/$USER/USB_DISKINIZIN_ADI/
     ```
  2. प्रोजेक्ट को सीधे USB में क्लोन करें:
     ```bash
     git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
     cd SansursuzLokalAIStudyosu-DDYZ
     ```
  3. शुरू करें:
     ```bash
     bash linux.sh
     ```
     > [!TIP]
     > **अनुमति की त्रुटि आए तो:** कुछ Linux डिस्ट्रीब्यूशन सुरक्षा के लिए एक्सटर्नल USB ड्राइव को `noexec` विकल्प के साथ जोड़ते हैं। अगर `./linux.sh` की अनुमति न मिले, तो सीधे `bash linux.sh` से शुरू करें।

---

### <a id="macos-kurulumu"></a> 🍏 macOS पर इंस्टॉलेशन

1. **चलाने की अनुमति दें:** टर्मिनल खोलें और प्रोजेक्ट फ़ोल्डर में चलाएँ:
   ```bash
   chmod +x mac.sh
   ```
2. **शुरू करें:**
   ```bash
   ./mac.sh
   ```
   > पहले से बना macOS इंजन **Apple Silicon (M1, M2, M3, M4 या नए)** प्रोसेसर के लिए अनुकूलित है और **Metal** GPU एक्सेलरेशन इस्तेमाल करता है।
3. **इस्तेमाल शुरू करें:** ब्राउज़र में `http://localhost:1420` खोलें।

---

## <a id="donanim"></a> 🖥️ हार्डवेयर अनुकूलता और एक्सेलरेशन

### Windows हार्डवेयर समर्थन

| ग्राफ़िक्स कार्ड / हार्डवेयर | तकनीक | एक्सेलरेशन | टिप्पणी |
| :--- | :--- | :--- | :--- |
| **NVIDIA RTX / GTX** | CUDA | 🟢 नेटिव हार्डवेयर | CUDA 12 ऑप्टिमाइज़ेशन के साथ सबसे ऊँचा परफ़ॉर्मेंस (`sd-cuda.exe`)। |
| **AMD Radeon** | Vulkan | 🟢 नेटिव हार्डवेयर | Vulkan API एक्सेलरेशन के साथ ऊँचा परफ़ॉर्मेंस (`sd-vulkan.exe`)। |
| **Intel Arc / Iris Xe** | Vulkan | 🟢 नेटिव हार्डवेयर | Intel GPU के लिए Vulkan एक्सेलरेशन इस्तेमाल होता है। |
| **इंटीग्रेटेड ग्राफ़िक्स / केवल CPU** | CPU | 🟡 CPU मोड | हार्डवेयर एक्सेलरेशन के बिना CPU कोर पर चलता है (धीमा)। |

### Linux हार्डवेयर समर्थन

| ग्राफ़िक्स कार्ड / हार्डवेयर | मुख्य इंजन | बैकअप इंजन | टिप्पणी |
| :--- | :--- | :--- | :--- |
| **NVIDIA** | CUDA / Vulkan | Vulkan / CPU | NVIDIA कार्ड अपने-आप पहचाने जाते हैं। तैयार CUDA बाइनरी इंस्टॉल करता है या सोर्स से बिल्ड करता है। |
| **AMD Radeon** | ROCm | Vulkan | ROCm ड्राइवर इंस्टॉल हों तो AMD पर सबसे ऊँचा परफ़ॉर्मेंस देता है। |
| **Intel Arc / इंटीग्रेटेड** | Vulkan | CPU | Vulkan API के ज़रिए कई निर्माताओं का समर्थन। |
| **Intel Core Ultra NPU** | OpenVINO NPU | CPU | Intel Linux NPU ड्राइवर, kernel 6.6+ और `./linux.sh --setup-openvino` ज़रूरी। |
| **केवल CPU** | CPU | - | हर सिस्टम पर प्रोसेसर से चलता है। |

### macOS हार्डवेयर समर्थन

| हार्डवेयर आर्किटेक्चर | मुख्य एक्सेलरेशन | टिप्पणी |
| :--- | :--- | :--- |
| **Apple Silicon (M1 - M4)** | Metal GPU / Neural Engine | आधिकारिक ARM64 इंजन के साथ मेमोरी और GPU का बेहतरीन इस्तेमाल। |

---

## <a id="sss"></a> ❓ समस्या समाधान और आम सवाल

* **एनवायरनमेंट रीसेट और ठीक करना:**  
  अगर कोई हिस्सा अधूरा डाउनलोड हुआ हो या आप एनवायरनमेंट साफ़ करना चाहें, तो `scripts/reset/reset.ps1` (Windows) या `scripts/reset/reset.sh` (Linux/macOS) चलाएँ। इससे आपके मॉडल या बनी हुई इमेज **नहीं** मिटतीं, केवल इंजन और कैश नए होते हैं।

* **Linux `GLIBC_2.38 not found` त्रुटि:**  
  पहले से बने Linux इंजन को आधुनिक `glibc 2.38+` लाइब्रेरी (Ubuntu 24.04, Fedora 40+, Mint 22 आदि) चाहिए। पुराने डिस्ट्रीब्यूशन पर ऑपरेटिंग सिस्टम अपडेट करें या इंजन सोर्स से बिल्ड करें।

* **पोर्ट टकराव (पोर्ट व्यस्त होने की चेतावनी):**  
  वेब इंटरफ़ेस डिफ़ॉल्ट रूप से पोर्ट `1420` पर चलता है। अगर वह व्यस्त हो, तो सिस्टम अपने-आप अगला ख़ाली पोर्ट ढूँढ लेता है।

* **Linux पर दो GPU / इंटीग्रेटेड ग्राफ़िक्स में से चुनना:**  
  दो ग्राफ़िक्स कार्ड वाले Linux लैपटॉप पर Vulkan इंजन से अलग (discrete) कार्ड ही इस्तेमाल करवाने के लिए ऐप इस तरह शुरू करें:  
  `SD_VULKAN_DEVICE=vulkan1 ./linux.sh`

* **Windows `0xC0000135` (DLL नहीं मिली) त्रुटि:**  
  इसका मतलब है कि सिस्टम में ज़रूरी ग्राफ़िक्स ड्राइवर या Vulkan/CUDA रनटाइम नहीं है। अपना ग्राफ़िक्स ड्राइवर (NVIDIA Game Ready / AMD Adrenalin) अपडेट करें।

---

## <a id="derleme"></a> 🛠️ सोर्स से बिल्ड करना (एडवांस्ड)

अगर आप पुराना Linux डिस्ट्रीब्यूशन या ख़ास हार्डवेयर इस्तेमाल करते हैं, तो बैकएंड इंजन अपने सिस्टम पर शुरू से बिल्ड कर सकते हैं:

### ज़रूरी चीज़ें
* `git`, `cmake`, `make` (या `ninja`) और आधुनिक C++17 कंपाइलर (`g++` / `clang++`)।
* **CUDA के लिए:** NVIDIA CUDA Toolkit (`nvcc`)।
* **Vulkan के लिए:** Vulkan SDK और `glslc` पैकेज।

### बिल्ड के चरण:
```bash
# 1. सोर्स रिपॉज़िटरी क्लोन करें
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. अपने हार्डवेयर के अनुसार कॉन्फ़िगर करें (कोई एक चुनें):
# CUDA (NVIDIA):
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan (AMD / Intel):
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal:
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. बिल्ड शुरू करें
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. बनी हुई बाइनरी को प्रोजेक्ट के सही फ़ोल्डर में कॉपी करें
cp bin/sd* /yol/SansursuzLokalAIStudyosu-DDYZ/app/backend/linux/vulkan/sd-vulkan
```

---

## <a id="lisans"></a> 📜 लाइसेंस

यह प्रोजेक्ट **[MIT लाइसेंस](LICENSE)** के तहत जारी किया गया है। इसमें इस्तेमाल हुए `stable-diffusion.cpp` और `llama.cpp` प्रोजेक्ट के अपने ओपन सोर्स लाइसेंस (MIT) हैं। आपके डाउनलोड किए गए AI मॉडल पर उनकी अपनी शर्तें लागू होती हैं।

---

## <a id="tesekkur"></a> 🤝 आभार

यह प्रोजेक्ट [techjarves](https://github.com/techjarves) के बनाए मूल प्रोजेक्ट **[Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)** पर आधारित है; इसे नए सिरे से व्यवस्थित किया गया, तुर्की में अनुवाद किया गया और इसमें नई सुविधाएँ जोड़ी गईं। ओपन सोर्स जगत में इस क़ीमती योगदान के लिए **techjarves** का धन्यवाद।

* **मूल प्रोजेक्ट:** [techjarves/Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)
* **यह वर्शन:** तुर्की इंटरफ़ेस, बेहतर मॉडल डाउनलोड, एक क्लिक में बेहतर मॉडल मैनेजमेंट और अतिरिक्त प्लेटफ़ॉर्म का समर्थन।

---

## <a id="iletisim"></a> 📢 संपर्क और कम्युनिटी

* 📺 **हमारा YouTube चैनल:** [Derine Dalıyoruz: Yapay Zeka (DD:YZ)](https://www.youtube.com/@derinedaliyoruzyapayzeka)
* 📧 **ईमेल:** [divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)

प्रोजेक्ट पसंद आया हो तो GitHub पर **⭐ स्टार** देकर और हमारे YouTube चैनल को सब्सक्राइब करके साथ दें!
