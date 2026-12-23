[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Sansürsüz Lokal AI Stüdyosu - DD:YZ

<p align="center">
  <img src="logo.png" alt="Sansürsüz Lokal AI Stüdyosu - DD:YZ logo" width="180" />
</p>

<p align="center">
  <strong>Studio d'IA entièrement portable et 100 % local pour Windows, Linux et macOS, sans installation séparée : Stable Diffusion (génération d'images), LLM (chat IA), Whisper (parole vers texte) et Kokoro (texte vers parole). Fonctionne avec l'accélération GPU NVIDIA/AMD/Intel et Apple Silicon.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge&logo=offline" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://youtu.be/iykgwvycFio">📺 Voir la vidéo d'installation et de présentation (chaîne DD:YZ, en turc)</a>
</p>

> ℹ️ L'interface de l'application est en turc. Les noms de menus ci-dessous sont en turc, avec leur sens entre parenthèses.

> [!IMPORTANT]
> ### ⚠️ Mise à jour rapide pour les anciens téléchargements (25 octobre 2026)
> **Si vous avez téléchargé le projet après le 25 octobre 2026, ignorez cette partie ; vous avez déjà la version la plus récente et corrigée.**
>
> Si vous l'avez téléchargé **avant le 25 octobre 2026**, ces **3 étapes simples** suffisent pour obtenir les correctifs de sécurité de Node.js (CVE-2026-111497, CVE-2026-105482, etc.) et du serveur *(vos modèles d'IA et vos résultats ne sont pas supprimés)* :
>
> 1. **Mettez les fichiers à jour :** exécutez `git pull` ou téléchargez le nouveau code depuis GitHub et copiez-le par-dessus votre dossier.
> 2. **Supprimez l'ancien dossier Node.js :**
>    * **Windows :** supprimez le dossier `app/tools/node-win`.
>    * **Linux :** supprimez le dossier `app/tools/node-linux`.
>    * **macOS :** supprimez le dossier `app/tools/node-mac`.
> 3. **Lancez le projet :** exécutez `windows.bat` (ou `linux.sh` / `mac.sh`). Il détecte le dossier manquant et télécharge automatiquement la version corrigée **Node.js v22.23.4 LTS**.

---

## 📑 Sommaire

* [Qu'est-ce que Sansürsüz Lokal AI Stüdyosu ?](#nedir)
* [Points forts](#ozellikler)
* [Avis de sécurité et de mise à jour (25 octobre 2026)](#guvenlik)
* [Espaces de travail et architecture des moteurs](#mimari)
* [Modèles pris en charge](#modeller)
* [Structure des dossiers](#yapi)
* [Démarrage (installation et lancement)](#baslarken)
  * [Installation sous Windows](#windows-kurulumu)
  * [Installation sous Linux](#linux-kurulumu)
  * [Installation sous macOS](#macos-kurulumu)
* [Compatibilité matérielle et accélération](#donanim)
* [Dépannage et questions fréquentes](#sss)
* [Compiler depuis les sources (avancé)](#derleme)
* [Licence](#lisans)
* [Remerciements](#tesekkur)
* [Contact et communauté](#iletisim)

---

## <a id="nedir"></a> 💡 Qu'est-ce que Sansürsüz Lokal AI Stüdyosu ?

**Sansürsüz Lokal AI Stüdyosu - DD:YZ** (« Studio d'IA local sans censure » en turc) est un centre d'IA local tout-en-un pour Windows, Linux et macOS : entièrement hors ligne, portable et autonome (*self-contained*). Contrairement aux services cloud, il fonctionne entièrement sur votre propre matériel, sans censure, filtrage de contenu, pistage, abonnement ni connexion obligatoire.

Il réunit quatre grandes fonctions d'IA locales dans une seule interface de bureau facile à utiliser :

1. 🎨 **Génération d'images (Stable Diffusion) :** créez et modifiez hors ligne des images de haute qualité et sans censure avec des modèles `.safetensors`, `.gguf` ou `.ckpt`.
2. 💬 **Chat texte (LLM) :** discutez en privé et sans limite avec des modèles de langage open source (format GGUF) grâce au `llama.cpp` officiel, très performant.
3. 🎙️ **Parole vers texte (Whisper STT) :** convertissez en texte enregistrements, micro et conversations avec le moteur intégré `whisper.cpp`.
4. 🔊 **Texte vers parole (Kokoro TTS) :** écoutez hors ligne et avec une voix naturelle les réponses de l'IA grâce au modèle ONNX `Kokoro-82M`.

---

## <a id="ozellikler"></a> ✨ Points forts

* 🔒 **100 % hors ligne et privé :** toute l'inférence IA se fait sur votre matériel. Ni connexion internet, ni télémétrie, ni journal cloud, ni clé API.
* 📦 **Aucune installation compliquée (portable) :** inutile d'installer Node.js, Python ou des paquets complexes dans le système. Le projet tient dans un dossier indépendant et fonctionne même depuis une clé USB.
* ⚡ **Accélération matérielle automatique :** détecte votre système et active NVIDIA (CUDA), AMD (ROCm / Vulkan), Intel (Vulkan / OpenVINO NPU) ou Apple Silicon (Metal).
* 📥 **Gestionnaire de modèles intégré :** téléchargez et gérez en un clic, dans l'application, les modèles ouverts de Hugging Face.
* 📊 **Suivi des performances en direct :** suivez l'utilisation du CPU, de la RAM, du GPU et de la VRAM dans l'interface web.
* 🖼️ **Galerie locale des résultats :** conserve toutes les images générées, les paramètres du prompt et les métadonnées JSON dans une galerie bien rangée.

---

## <a id="guvenlik"></a> 🛡️ Avis de sécurité et de mise à jour (25 octobre 2026)

Le 25 octobre 2026, le projet a été contrôlé à partir des bulletins de sécurité publiés entre le 21 et le 25 octobre. Node.js portable est passé à `v22.23.4 LTS` et `vite` à `^8.3.3`, le serveur local a été limité à `127.0.0.1` et protégé contre le path traversal, et la recherche web a été renforcée contre les attaques SSRF. Les failles PHP annoncées la même semaine ne concernent pas le projet, qui ne contient pas de PHP. Le rapport complet se trouve dans le [README en turc](README.md#guvenlik).

---

## <a id="mimari"></a> 🏗️ Espaces de travail et architecture des moteurs

Pour ne pas gaspiller la RAM ni la mémoire graphique (VRAM), les moteurs texte et image s'excluent mutuellement par défaut. L'interface permet de passer d'un espace de travail à l'autre en un clic :

* **Génération d'images :** utilise le moteur optimisé `stable-diffusion.cpp`. Les modèles d'image sont stockés dans `app/models/`.
* **Chat texte :** utilise le moteur serveur portable `llama.cpp`. Les modèles de langage (`.gguf`) sont stockés dans `app/llm-models/`.
* **Reconnaissance vocale (Whisper) :** utilise le moteur `whisper.cpp` pour traiter le micro ou les fichiers audio (`app/speech-models/`).
* **Réponses vocales (Kokoro TTS) :** utilise l'environnement `kokoro-js` pour transformer le texte en voix naturelle (`app/tts-models/`).

---

## <a id="modeller"></a> 🧠 Modèles pris en charge

L'application est optimisée pour les modèles locaux en un seul fichier, que les moteurs intégrés chargent directement.

### Modèles de génération d'images

| Type de modèle | Prise en charge | Emplacement | Remarques |
| :--- | :--- | :--- | :--- |
| **Stable Diffusion 1.5 Checkpoint** | ✅ Complète | `app/models/` | Vitesse et compatibilité maximales. Utilise des fichiers `.safetensors` ou `.ckpt`. |
| **SDXL Checkpoint** | ✅ Complète | `app/models/` | Haute résolution et haute qualité. Demande plus de VRAM que SD 1.5. |
| **GGUF SD/SDXL en un seul fichier** | ⚠️ Limitée | `app/models/` | Seuls les checkpoints GGUF regroupés dans un fichier unique et autonome sont pris en charge. |
| **Modèles d'image OpenVINO** | ⚡ Intel NPU | `app/openvino-models/` | Téléchargeables depuis Model Yöneticisi (Gestionnaire de modèles) après l'installation du NPU Intel Core Ultra. |
| **Modèles d'image CoreML** | 🍎 Apple Silicon | `app/models/` | Fonctionne sous macOS avec Apple Silicon et l'optimisation CoreML. |
| **Flux, Hunyuan, Wan, Z-Image en plusieurs fichiers** | ❌ Non pris en charge | - | Les workflows complexes qui demandent des fichiers séparés (diffusion, VAE, text-encoder) ne peuvent pas être chargés en un clic. |
| **LoRA / ControlNet / VAE seul** | ❌ Non pris en charge | - | Les composants auxiliaires ne peuvent pas être lancés comme des modèles indépendants. |

#### Quelques modèles d'image recommandés dans le gestionnaire de modèles :

| Modèle | Fichier | Architecture | Taille | Usage conseillé |
| :--- | :--- | :--- | :--- | :--- |
| **Juggernaut XL v9 Lightning** | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | Portraits et paysages photoréalistes de haute qualité (rapide, 4-8 étapes). |
| **DreamShaper XL Lightning** | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | Illustration, art numérique, fantasy et rendus de style 3D. |
| **DreamShaper 8** | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | Génération polyvalente, rapide et peu gourmande en mémoire pour les GPU d'entrée et de milieu de gamme. |
| **CyberRealistic V8** | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | Modèle SD 1.5 léger pour des personnes et des décors réalistes. |
| **Rev Animated** | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | Images de style anime, dessin stylisé et animation. |

---

### Modèles de texte, de reconnaissance et de synthèse vocales

| Espace de travail | Formats pris en charge | Emplacement | Remarques |
| :--- | :--- | :--- | :--- |
| **Chat texte (LLM)** | `.gguf` (llama.cpp) | `app/llm-models/` | Tous les modèles de langage ouverts au format GGUF : Qwen 2.5, Llama 3, Mistral, Gemma, etc. Un fichier `mmproj` compatible peut être ajouté pour la vision. |
| **Parole vers texte (STT)** | whisper.cpp `.bin` | `app/speech-models/` | Modèles Whisper au format GGML (`base`, `small`, `medium`, etc.). |
| **Texte vers parole (TTS)** | `.json` et poids Kokoro | `app/tts-models/` | Voix naturelle avec l'environnement Kokoro intégré. Il n'y a pas de voix turque. |

---

## <a id="yapi"></a> 📁 Structure des dossiers

```text
SansursuzLokalAIStudyosu-DDYZ/
├── windows.bat                # Lanceur Windows (double-cliquez pour l'ouvrir)
├── linux.sh                   # Lanceur Linux (à exécuter dans le terminal)
├── mac.sh                     # Lanceur macOS (à exécuter dans le terminal)
├── LICENSE                    # Licence open source MIT
├── README.md                  # Documentation détaillée en turc
├── scripts/
│   ├── setup/                 # Scripts d'installation automatique par plateforme
│   ├── reset/                 # Outils de réinstallation propre et de réinitialisation
│   ├── server/                # Serveur web local Node.js et gestion des processus
│   └── build/                 # Aides facultatives à la compilation
└── app/
    ├── frontend/              # Code source de l'interface web (React + Vite)
    ├── models/                # Modèles d'image (.safetensors, .ckpt)
    ├── llm-models/            # Modèles de langage (.gguf)
    ├── speech-models/         # Modèles vocaux Whisper (.bin)
    ├── tts-models/            # Modèles de voix Kokoro
    └── outputs/               # Images générées et leurs paramètres
```

---

## <a id="baslarken"></a> 🚀 Démarrage (installation et lancement)

Vérifiez qu'un navigateur récent (Chrome, Edge, Brave, Firefox, etc.) est installé, puis suivez les étapes de votre système d'exploitation :

### <a id="windows-kurulumu"></a> 🪟 Installation sous Windows

1. **Lancez :** double-cliquez sur `windows.bat`.
   > *Au premier lancement, le script télécharge et configure automatiquement l'environnement Node.js portable et les moteurs GPU/CPU adaptés à votre système.*
2. **Ajoutez des modèles :** déposez vos modèles dans les dossiers correspondants ou téléchargez-les en un clic dans l'onglet **Model Yöneticisi** (Gestionnaire de modèles).
3. **Commencez :** `http://localhost:1420` s'ouvre automatiquement dans le navigateur.

---

### <a id="linux-kurulumu"></a> 🐧 Installation sous Linux

#### 1. Installation standard et lancement dans le terminal
Pour installer depuis le terminal sous Ubuntu, Debian, Fedora, Arch, Linux Mint et distributions similaires :

1. **Clonez le dépôt :**
   ```bash
   git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
   cd SansursuzLokalAIStudyosu-DDYZ
   ```

2. **Donnez les droits d'exécution :**
   ```bash
   chmod +x linux.sh scripts/setup/*.sh
   ```

3. **Lancez l'application :**
   ```bash
   ./linux.sh
   ```
   > [!NOTE]
   > **Premier lancement :** le script installe l'environnement Node.js portable pour Linux et les moteurs GPU/CPU dans `app/`, puis ouvre le navigateur.
   > - **Utilisateurs NVIDIA :** l'accélération CUDA est détectée ou installée automatiquement.
   > - **GPU AMD Radeon :** lancez `./linux.sh --max-perf` pour ajouter la prise en charge de ROCm.
   > - **Intel Core Ultra NPU :** utilisez `./linux.sh --setup-openvino` pour la prise en charge d'OpenVINO NPU.

4. **Chargez des modèles :** téléchargez-les en un clic dans l'onglet **Model Yöneticisi** (Gestionnaire de modèles) ou placez les vôtres dans `app/models/` ou `app/llm-models/`.

#### 2. Installation sur clé USB / disque externe (usage portable)
Le projet est **100 % autonome (self-contained)** : il n'installe aucun paquet global dans le système. Moteurs, réglages et modèles restent dans le dossier du projet (`app/`). Le studio peut donc fonctionner directement depuis une clé USB ou un SSD externe.

* **⚠️ Système de fichiers de la clé USB (important) :**
  * **N'utilisez pas FAT32 :** FAT32 n'accepte pas les fichiers de **plus de 4 Go**. Les modèles d'IA font souvent 4-8 Go ou plus, le téléchargement s'arrêterait donc en cours de route.
  * **Formats conseillés :** **exFAT** ou **NTFS** pour un usage commun Windows et Linux, **ext4** pour Linux uniquement (USB 3.0+ ou SSD externe recommandé).

* **Lancement depuis la clé USB, pas à pas :**
  1. Branchez la clé USB et ouvrez son dossier dans le terminal :
     ```bash
     cd /media/$USER/USB_DISKINIZIN_ADI/
     ```
  2. Clonez le projet directement sur la clé USB :
     ```bash
     git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
     cd SansursuzLokalAIStudyosu-DDYZ
     ```
  3. Lancez-le :
     ```bash
     bash linux.sh
     ```
     > [!TIP]
     > **En cas d'erreur de droits :** certaines distributions Linux montent les disques USB externes avec l'option `noexec` par sécurité. Si `./linux.sh` est refusé, lancez `bash linux.sh`.

---

### <a id="macos-kurulumu"></a> 🍏 Installation sous macOS

1. **Donnez les droits d'exécution :** ouvrez le terminal et exécutez dans le dossier du projet :
   ```bash
   chmod +x mac.sh
   ```
2. **Lancez :**
   ```bash
   ./mac.sh
   ```
   > Le moteur macOS précompilé est optimisé pour **Apple Silicon (M1, M2, M3, M4 ou plus récent)** et utilise l'accélération GPU **Metal**.
3. **Commencez :** ouvrez `http://localhost:1420` dans le navigateur.

---

## <a id="donanim"></a> 🖥️ Compatibilité matérielle et accélération

### Matériel pris en charge sous Windows

| Carte graphique / matériel | Technologie | Accélération | Remarques |
| :--- | :--- | :--- | :--- |
| **NVIDIA RTX / GTX** | CUDA | 🟢 Matérielle native | Performances maximales avec les optimisations CUDA 12 (`sd-cuda.exe`). |
| **AMD Radeon** | Vulkan | 🟢 Matérielle native | Hautes performances grâce à l'API Vulkan (`sd-vulkan.exe`). |
| **Intel Arc / Iris Xe** | Vulkan | 🟢 Matérielle native | L'accélération Vulkan est utilisée pour les GPU Intel. |
| **Graphique intégré / CPU seul** | CPU | 🟡 Mode CPU | Fonctionne sur les cœurs du CPU sans accélération matérielle (plus lent). |

### Matériel pris en charge sous Linux

| Carte graphique / matériel | Moteur principal | Moteur de secours | Remarques |
| :--- | :--- | :--- | :--- |
| **NVIDIA** | CUDA / Vulkan | Vulkan / CPU | Les cartes NVIDIA sont détectées automatiquement. Installe le binaire CUDA prêt à l'emploi ou le compile depuis les sources. |
| **AMD Radeon** | ROCm | Vulkan | Offre les meilleures performances AMD si les pilotes ROCm sont installés. |
| **Intel Arc / intégré** | Vulkan | CPU | Prise en charge multi-constructeurs par l'API Vulkan. |
| **Intel Core Ultra NPU** | OpenVINO NPU | CPU | Nécessite le pilote Intel NPU pour Linux, le noyau 6.6+ et `./linux.sh --setup-openvino`. |
| **CPU seul** | CPU | - | Fonctionne sur le processeur de tous les systèmes. |

### Matériel pris en charge sous macOS

| Architecture matérielle | Accélération principale | Remarques |
| :--- | :--- | :--- |
| **Apple Silicon (M1 - M4)** | Metal GPU / Neural Engine | Excellente efficacité mémoire et GPU avec le moteur ARM64 officiel. |

---

## <a id="sss"></a> ❓ Dépannage et questions fréquentes

* **Réinitialiser et réparer l'environnement :**  
  Si un composant est incomplet ou si vous voulez repartir d'un environnement propre, exécutez `scripts/reset/reset.ps1` (Windows) ou `scripts/reset/reset.sh` (Linux/macOS). Vos modèles et images générées ne sont **pas** supprimés ; seuls les moteurs et le cache sont renouvelés.

* **Erreur Linux `GLIBC_2.38 not found` :**  
  Les moteurs Linux précompilés ont besoin des bibliothèques récentes `glibc 2.38+` (Ubuntu 24.04, Fedora 40+, Mint 22, etc.). Avec une distribution plus ancienne, mettez le système à jour ou compilez les moteurs depuis les sources.

* **Conflit de port (port déjà utilisé) :**  
  L'interface web utilise par défaut le port `1420`. S'il est occupé, l'application cherche automatiquement le port libre suivant.

* **Choix entre deux GPU / graphique intégré sous Linux :**  
  Sur un portable Linux à deux cartes graphiques, lancez l'application ainsi pour forcer le moteur Vulkan à utiliser la carte dédiée :  
  `SD_VULKAN_DEVICE=vulkan1 ./linux.sh`

* **Erreur Windows `0xC0000135` (DLL manquante) :**  
  Le pilote graphique requis ou l'environnement Vulkan/CUDA manque sur votre système. Mettez à jour le pilote graphique (NVIDIA Game Ready / AMD Adrenalin).

---

## <a id="derleme"></a> 🛠️ Compiler depuis les sources (avancé)

Avec une ancienne distribution Linux ou un matériel particulier, vous pouvez compiler vous-même les moteurs sur votre système :

### Prérequis
* `git`, `cmake`, `make` (ou `ninja`) et un compilateur C++17 récent (`g++` / `clang++`).
* **Pour CUDA :** NVIDIA CUDA Toolkit (`nvcc`).
* **Pour Vulkan :** le Vulkan SDK et le paquet `glslc`.

### Étapes de compilation :
```bash
# 1. Clonez le dépôt source
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. Configurez selon votre matériel (choisissez une option) :
# CUDA (NVIDIA):
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan (AMD / Intel):
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal:
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. Lancez la compilation
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. Copiez les binaires obtenus dans le dossier correspondant du projet
cp bin/sd* /yol/SansursuzLokalAIStudyosu-DDYZ/app/backend/linux/vulkan/sd-vulkan
```

---

## <a id="lisans"></a> 📜 Licence

Ce projet est publié sous **[licence MIT](LICENSE)**. Les projets `stable-diffusion.cpp` et `llama.cpp` qu'il utilise ont leurs propres licences open source (MIT). Les modèles d'IA que vous téléchargez sont soumis à leurs propres conditions d'utilisation.

---

## <a id="tesekkur"></a> 🤝 Remerciements

Ce projet est une version restructurée, traduite en turc et enrichie de nouvelles fonctions du projet d'origine **[Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)**, développé par [techjarves](https://github.com/techjarves). Merci à **techjarves** pour cette précieuse contribution à l'open source.

* **Projet d'origine :** [techjarves/Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)
* **Cette version :** interface en turc, téléchargement des modèles optimisé, meilleure gestion des modèles en un clic et prise en charge d'autres plateformes.

---

## <a id="iletisim"></a> 📢 Contact et communauté

* 📺 **Notre chaîne YouTube :** [Derine Dalıyoruz: Yapay Zeka (DD:YZ)](https://www.youtube.com/@derinedaliyoruzyapayzeka)
* 📧 **E-mail :** [divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)

Si le projet vous plaît, soutenez-nous avec une **⭐ étoile** sur GitHub et en vous abonnant à notre chaîne YouTube !
