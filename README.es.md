[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Sansürsüz Lokal AI Stüdyosu - DD:YZ

<p align="center">
  <img src="logo.png" alt="Sansürsüz Lokal AI Stüdyosu - DD:YZ logo" width="180" />
</p>

<p align="center">
  <strong>Estudio de IA totalmente portátil y 100 % local para Windows, Linux y macOS que no necesita instalación aparte: Stable Diffusion (generación de imágenes), LLM (chat con IA), Whisper (voz a texto) y Kokoro (texto a voz). Funciona con aceleración de GPU NVIDIA/AMD/Intel y Apple Silicon.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge&logo=offline" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://youtu.be/iykgwvycFio">📺 Mira el vídeo de instalación y presentación (canal DD:YZ, en turco)</a>
</p>

> ℹ️ La interfaz de la aplicación está en turco. Los nombres de los menús aparecen abajo en turco, con su significado entre paréntesis.

> [!IMPORTANT]
> ### ⚠️ Actualización rápida para descargas anteriores (25 de octubre de 2026)
> **Si descargaste el proyecto después del 25 de octubre de 2026, ignora esta sección: ya tienes la versión más reciente y corregida.**
>
> Si lo descargaste **antes del 25 de octubre de 2026**, basta con estos **3 pasos sencillos** para recibir los parches de seguridad de Node.js (CVE-2026-111497, CVE-2026-105482, etc.) y del servidor *(tus modelos de IA y resultados no se borran)*:
>
> 1. **Actualiza los archivos:** ejecuta `git pull` o descarga el código nuevo de GitHub y cópialo sobre tu carpeta actual.
> 2. **Borra la carpeta antigua de Node.js:**
>    * **Windows:** borra la carpeta `app/tools/node-win`.
>    * **Linux:** borra la carpeta `app/tools/node-linux`.
>    * **macOS:** borra la carpeta `app/tools/node-mac`.
> 3. **Inicia el proyecto:** ejecuta `windows.bat` (o `linux.sh` / `mac.sh`). Detectará la carpeta que falta y descargará automáticamente la versión corregida **Node.js v22.23.4 LTS**.

---

## 📑 Contenido

* [¿Qué es Sansürsüz Lokal AI Stüdyosu?](#nedir)
* [Características principales](#ozellikler)
* [Aviso de seguridad y actualización (25 de octubre de 2026)](#guvenlik)
* [Espacios de trabajo y arquitectura de motores](#mimari)
* [Modelos compatibles](#modeller)
* [Estructura de carpetas](#yapi)
* [Primeros pasos (instalación y arranque)](#baslarken)
  * [Instalación en Windows](#windows-kurulumu)
  * [Instalación en Linux](#linux-kurulumu)
  * [Instalación en macOS](#macos-kurulumu)
* [Compatibilidad de hardware y aceleración](#donanim)
* [Solución de problemas y preguntas frecuentes](#sss)
* [Compilar desde el código fuente (avanzado)](#derleme)
* [Licencia](#lisans)
* [Agradecimientos](#tesekkur)
* [Contacto y comunidad](#iletisim)

---

## <a id="nedir"></a> 💡 ¿Qué es Sansürsüz Lokal AI Stüdyosu?

**Sansürsüz Lokal AI Stüdyosu - DD:YZ** («Estudio de IA local sin censura» en turco) es un centro de IA local todo en uno para Windows, Linux y macOS: totalmente sin conexión, portátil y autónomo (*self-contained*). A diferencia de los sistemas en la nube, funciona por completo en tu propio equipo, sin censura, filtros de contenido, seguimiento, cuotas de suscripción ni inicio de sesión obligatorio.

Reúne cuatro funciones principales de IA local en una sola interfaz de escritorio fácil de usar:

1. 🎨 **Generación de imágenes (Stable Diffusion):** crea y edita sin conexión imágenes de alta calidad y sin censura con modelos `.safetensors`, `.gguf` o `.ckpt`.
2. 💬 **Chat de texto (LLM):** chatea de forma privada y sin límites con modelos de lenguaje de código abierto (formato GGUF) gracias al `llama.cpp` oficial, de alto rendimiento.
3. 🎙️ **Voz a texto (Whisper STT):** convierte en texto grabaciones, entrada de micrófono y conversaciones con el motor integrado `whisper.cpp`.
4. 🔊 **Texto a voz (Kokoro TTS):** escucha sin conexión y con voz natural las respuestas de la IA gracias al modelo ONNX `Kokoro-82M`.

---

## <a id="ozellikler"></a> ✨ Características principales

* 🔒 **100 % sin conexión y privado:** toda la inferencia de IA se hace en tu equipo. No hace falta conexión a internet, telemetría, registros en la nube ni clave API.
* 📦 **Sin complicaciones de instalación (portátil):** no tienes que instalar Node.js, Python ni paquetes complejos en el sistema. El proyecto vive en una carpeta independiente y puede ejecutarse incluso desde una memoria USB.
* ⚡ **Aceleración automática por hardware:** detecta tu sistema y activa NVIDIA (CUDA), AMD (ROCm / Vulkan), Intel (Vulkan / OpenVINO NPU) o Apple Silicon (Metal).
* 📥 **Gestor de modelos integrado:** descarga y gestiona con un clic, dentro de la aplicación, los modelos abiertos de Hugging Face.
* 📊 **Monitor de rendimiento en vivo:** consulta en la interfaz web el uso de CPU, RAM, GPU y VRAM en tiempo real.
* 🖼️ **Galería local de resultados:** guarda todas las imágenes generadas, los parámetros del prompt y los metadatos JSON en una galería ordenada.

---

## <a id="guvenlik"></a> 🛡️ Aviso de seguridad y actualización (25 de octubre de 2026)

El 25 de octubre de 2026 se revisó el proyecto según los boletines de seguridad publicados entre el 21 y el 25 de octubre. El Node.js portátil pasó a `v22.23.4 LTS` y `vite` a `^8.3.3`, el servidor local se limitó a `127.0.0.1` y se protegió contra path traversal, y la búsqueda web se reforzó contra SSRF. Las vulnerabilidades de PHP anunciadas esa misma semana no afectan al proyecto, porque no contiene PHP. El informe completo está en el [README en turco](README.md#guvenlik).

---

## <a id="mimari"></a> 🏗️ Espacios de trabajo y arquitectura de motores

Para no gastar RAM ni memoria gráfica (VRAM) sin necesidad, los motores de texto e imagen se excluyen entre sí de forma predeterminada. En la interfaz puedes cambiar de espacio de trabajo con un clic:

* **Generación de imágenes:** usa el motor optimizado `stable-diffusion.cpp`. Los modelos de imagen se guardan en `app/models/`.
* **Chat de texto:** usa el motor de servidor portátil `llama.cpp`. Los modelos de lenguaje (`.gguf`) se guardan en `app/llm-models/`.
* **Reconocimiento de voz (Whisper):** usa el motor `whisper.cpp` para procesar el micrófono o archivos de audio (`app/speech-models/`).
* **Respuestas habladas (Kokoro TTS):** usa el entorno `kokoro-js` para convertir texto en voz natural (`app/tts-models/`).

---

## <a id="modeller"></a> 🧠 Modelos compatibles

La aplicación está optimizada para modelos locales de un solo archivo que los motores integrados pueden cargar directamente.

### Modelos de generación de imágenes

| Tipo de modelo | Compatibilidad | Ubicación | Notas |
| :--- | :--- | :--- | :--- |
| **Stable Diffusion 1.5 Checkpoint** | ✅ Compatible | `app/models/` | Máxima velocidad y compatibilidad. Usa archivos `.safetensors` o `.ckpt`. |
| **SDXL Checkpoint** | ✅ Compatible | `app/models/` | Alta resolución y calidad. Necesita más VRAM que SD 1.5. |
| **GGUF de SD/SDXL en un solo archivo** | ⚠️ Limitado | `app/models/` | Solo se admiten checkpoints GGUF empaquetados en un único archivo independiente. |
| **Modelos de imagen OpenVINO** | ⚡ Intel NPU | `app/openvino-models/` | Se pueden descargar desde Model Yöneticisi (Gestor de modelos) tras instalar la NPU Intel Core Ultra. |
| **Modelos de imagen CoreML** | 🍎 Apple Silicon | `app/models/` | Funciona en macOS con Apple Silicon y optimización CoreML. |
| **Flux, Hunyuan, Wan y Z-Image en varios archivos** | ❌ No compatible | - | Los flujos complejos que necesitan archivos separados de difusión, VAE y text-encoder no se pueden cargar con un clic. |
| **LoRA / ControlNet / VAE suelto** | ❌ No compatible | - | Los componentes auxiliares no pueden iniciarse como modelos independientes. |

#### Algunos modelos de imagen recomendados en el gestor de modelos:

| Modelo | Archivo | Arquitectura | Tamaño | Uso recomendado |
| :--- | :--- | :--- | :--- | :--- |
| **Juggernaut XL v9 Lightning** | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | Retratos y paisajes fotorrealistas de alta calidad (rápido, 4-8 pasos). |
| **DreamShaper XL Lightning** | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | Ilustración, arte digital, fantasía y resultados con estilo render 3D. |
| **DreamShaper 8** | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | Generación rápida de uso general y con poca memoria para GPU de gama media y de entrada. |
| **CyberRealistic V8** | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | Modelo SD 1.5 ligero para personas y entornos realistas. |
| **Rev Animated** | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | Imágenes de anime, dibujo estilizado y estilo animación. |

---

### Modelos de texto, reconocimiento y síntesis de voz

| Espacio de trabajo | Formatos compatibles | Ubicación | Notas |
| :--- | :--- | :--- | :--- |
| **Chat de texto (LLM)** | `.gguf` (llama.cpp) | `app/llm-models/` | Todos los modelos de lenguaje abiertos en formato GGUF: Qwen 2.5, Llama 3, Mistral, Gemma, etc. Para visión se puede añadir un archivo `mmproj` compatible. |
| **Voz a texto (STT)** | whisper.cpp `.bin` | `app/speech-models/` | Modelos Whisper en formato GGML (`base`, `small`, `medium`, etc.). |
| **Texto a voz (TTS)** | `.json` y pesos de Kokoro | `app/tts-models/` | Voz natural con el entorno Kokoro integrado. No incluye voz en turco. |

---

## <a id="yapi"></a> 📁 Estructura de carpetas

```text
SansursuzLokalAIStudyosu-DDYZ/
├── windows.bat                # Lanzador para Windows (ábrelo con doble clic)
├── linux.sh                   # Lanzador para Linux (ejecútalo en la terminal)
├── mac.sh                     # Lanzador para macOS (ejecútalo en la terminal)
├── LICENSE                    # Licencia de código abierto MIT
├── README.md                  # Documentación detallada en turco
├── scripts/
│   ├── setup/                 # Scripts de instalación automática por plataforma
│   ├── reset/                 # Herramientas de instalación limpia y restablecimiento
│   ├── server/                # Servidor web local Node.js y gestor de procesos
│   └── build/                 # Ayudas opcionales para compilar desde el código fuente
└── app/
    ├── frontend/              # Código fuente de la interfaz web (React + Vite)
    ├── models/                # Modelos de imagen (.safetensors, .ckpt)
    ├── llm-models/            # Modelos de lenguaje (.gguf)
    ├── speech-models/         # Modelos de voz Whisper (.bin)
    ├── tts-models/            # Modelos de voz Kokoro
    └── outputs/               # Imágenes generadas y sus parámetros
```

---

## <a id="baslarken"></a> 🚀 Primeros pasos (instalación y arranque)

Comprueba que tienes un navegador moderno (Chrome, Edge, Brave, Firefox, etc.) y sigue los pasos de tu sistema operativo:

### <a id="windows-kurulumu"></a> 🪟 Instalación en Windows

1. **Inicia:** haz doble clic en `windows.bat`.
   > *En el primer arranque, el script descarga y configura automáticamente el entorno portátil de Node.js y los motores de GPU/CPU adecuados para tu sistema.*
2. **Añade modelos:** copia los modelos descargados en las carpetas correspondientes o descárgalos con un clic en la pestaña **Model Yöneticisi** (Gestor de modelos).
3. **Empieza a usarlo:** `http://localhost:1420` se abrirá automáticamente en el navegador.

---

### <a id="linux-kurulumu"></a> 🐧 Instalación en Linux

#### 1. Instalación estándar y arranque desde la terminal
Para instalarlo desde la terminal en Ubuntu, Debian, Fedora, Arch, Linux Mint y distribuciones similares:

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
   cd SansursuzLokalAIStudyosu-DDYZ
   ```

2. **Da permiso de ejecución:**
   ```bash
   chmod +x linux.sh scripts/setup/*.sh
   ```

3. **Inicia la aplicación:**
   ```bash
   ./linux.sh
   ```
   > [!NOTE]
   > **Primer arranque:** el script instala en `app/` el entorno portátil de Node.js para Linux y los motores de GPU/CPU, y abre el navegador.
   > - **Usuarios de NVIDIA:** la aceleración CUDA se detecta o se instala automáticamente.
   > - **GPU AMD Radeon:** ejecuta `./linux.sh --max-perf` para añadir compatibilidad con ROCm.
   > - **Intel Core Ultra NPU:** usa `./linux.sh --setup-openvino` para la compatibilidad con OpenVINO NPU.

4. **Carga modelos:** descárgalos con un clic en la pestaña **Model Yöneticisi** (Gestor de modelos) o mueve los tuyos a `app/models/` o `app/llm-models/`.

#### 2. Instalación en memoria USB / disco externo (uso portátil)
El proyecto es **100 % autónomo (self-contained)**: no instala paquetes globales en el sistema operativo. Todos los motores, ajustes y modelos se guardan en la carpeta del propio proyecto (`app/`), así que puedes usar el estudio directamente desde una memoria USB o un SSD externo.

* **⚠️ Formato del sistema de archivos USB (importante):**
  * **No uses FAT32:** FAT32 no admite archivos individuales de **más de 4 GB**. Los modelos de IA suelen ocupar 4-8 GB o más, por lo que la descarga quedaría a medias.
  * **Formatos recomendados:** **exFAT** o **NTFS** para compartir entre Windows y Linux, **ext4** si solo usas Linux (se recomienda USB 3.0+ o un SSD externo).

* **Ejecución desde USB paso a paso:**
  1. Conecta la memoria USB y entra en su carpeta desde la terminal:
     ```bash
     cd /media/$USER/USB_DISKINIZIN_ADI/
     ```
  2. Clona el proyecto directamente en la memoria USB:
     ```bash
     git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
     cd SansursuzLokalAIStudyosu-DDYZ
     ```
  3. Inícialo:
     ```bash
     bash linux.sh
     ```
     > [!TIP]
     > **Si aparece un error de permisos:** algunas distribuciones de Linux montan los discos USB externos con la opción `noexec` por seguridad. Si se rechaza `./linux.sh`, inícialo con `bash linux.sh`.

---

### <a id="macos-kurulumu"></a> 🍏 Instalación en macOS

1. **Da permiso de ejecución:** abre la terminal y ejecuta en la carpeta del proyecto:
   ```bash
   chmod +x mac.sh
   ```
2. **Inicia:**
   ```bash
   ./mac.sh
   ```
   > El motor precompilado para macOS está optimizado para **Apple Silicon (M1, M2, M3, M4 o posterior)** y usa la aceleración de GPU **Metal**.
3. **Empieza a usarlo:** abre `http://localhost:1420` en el navegador.

---

## <a id="donanim"></a> 🖥️ Compatibilidad de hardware y aceleración

### Hardware compatible en Windows

| Tarjeta gráfica / hardware | Tecnología | Aceleración | Notas |
| :--- | :--- | :--- | :--- |
| **NVIDIA RTX / GTX** | CUDA | 🟢 Hardware nativo | Máximo rendimiento con optimizaciones CUDA 12 (`sd-cuda.exe`). |
| **AMD Radeon** | Vulkan | 🟢 Hardware nativo | Alto rendimiento con aceleración por la API Vulkan (`sd-vulkan.exe`). |
| **Intel Arc / Iris Xe** | Vulkan | 🟢 Hardware nativo | En las GPU Intel se usa la aceleración Vulkan. |
| **Gráficos integrados / solo CPU** | CPU | 🟡 Modo CPU | Funciona en los núcleos de la CPU sin aceleración por hardware (más lento). |

### Hardware compatible en Linux

| Tarjeta gráfica / hardware | Motor principal | Motor alternativo | Notas |
| :--- | :--- | :--- | :--- |
| **NVIDIA** | CUDA / Vulkan | Vulkan / CPU | Las tarjetas NVIDIA se detectan automáticamente. Instala el binario CUDA ya preparado o lo compila desde el código fuente. |
| **AMD Radeon** | ROCm | Vulkan | Ofrece el máximo rendimiento en AMD si los controladores ROCm están instalados. |
| **Intel Arc / integrada** | Vulkan | CPU | Compatibilidad con varios fabricantes mediante la API Vulkan. |
| **Intel Core Ultra NPU** | OpenVINO NPU | CPU | Requiere el controlador Intel NPU para Linux, kernel 6.6+ y `./linux.sh --setup-openvino`. |
| **Solo CPU** | CPU | - | Funciona en el procesador en todos los sistemas. |

### Hardware compatible en macOS

| Arquitectura | Aceleración principal | Notas |
| :--- | :--- | :--- |
| **Apple Silicon (M1 - M4)** | Metal GPU / Neural Engine | Excelente eficiencia de memoria y GPU con el motor oficial ARM64. |

---

## <a id="sss"></a> ❓ Solución de problemas y preguntas frecuentes

* **Restablecer y reparar el entorno:**  
  Si algún componente se descargó incompleto o quieres limpiar el entorno, ejecuta `scripts/reset/reset.ps1` (Windows) o `scripts/reset/reset.sh` (Linux/macOS). Esto **no** borra tus modelos ni las imágenes generadas; solo renueva los motores y la caché.

* **Error `GLIBC_2.38 not found` en Linux:**  
  Los motores precompilados para Linux necesitan las bibliotecas modernas `glibc 2.38+` (Ubuntu 24.04, Fedora 40+, Mint 22, etc.). Si usas una distribución más antigua, actualiza el sistema operativo o compila los motores desde el código fuente.

* **Conflicto de puerto (puerto ocupado):**  
  La interfaz web usa el puerto `1420` de forma predeterminada. Si está ocupado, el sistema busca automáticamente el siguiente puerto libre.

* **Elegir entre dos GPU / gráficos integrados en Linux:**  
  En portátiles Linux con dos tarjetas gráficas, inicia así la aplicación para forzar que el motor Vulkan use la tarjeta dedicada:  
  `SD_VULKAN_DEVICE=vulkan1 ./linux.sh`

* **Error `0xC0000135` (falta una DLL) en Windows:**  
  Indica que falta el controlador gráfico necesario o el entorno de Vulkan/CUDA. Actualiza el controlador (NVIDIA Game Ready / AMD Adrenalin).

---

## <a id="derleme"></a> 🛠️ Compilar desde el código fuente (avanzado)

Si usas una distribución de Linux antigua o un hardware especial, puedes compilar los motores desde cero en tu propio sistema:

### Requisitos
* `git`, `cmake`, `make` (o `ninja`) y un compilador moderno de C++17 (`g++` / `clang++`).
* **Para CUDA:** NVIDIA CUDA Toolkit (`nvcc`).
* **Para Vulkan:** Vulkan SDK y el paquete `glslc`.

### Pasos de compilación:
```bash
# 1. Clona el repositorio de origen
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. Configura según tu hardware (elige una opción):
# CUDA (NVIDIA):
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan (AMD / Intel):
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal:
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. Inicia la compilación
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. Copia los binarios resultantes en la carpeta correspondiente del proyecto
cp bin/sd* /yol/SansursuzLokalAIStudyosu-DDYZ/app/backend/linux/vulkan/sd-vulkan
```

---

## <a id="lisans"></a> 📜 Licencia

Este proyecto se publica bajo la **[licencia MIT](LICENSE)**. Los proyectos `stable-diffusion.cpp` y `llama.cpp` que utiliza tienen sus propias licencias de código abierto (MIT). Los modelos de IA que descargues están sujetos a sus propias condiciones de uso.

---

## <a id="tesekkur"></a> 🤝 Agradecimientos

Este proyecto es una versión reestructurada, traducida al turco y ampliada con nuevas funciones del proyecto original **[Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)**, creado por [techjarves](https://github.com/techjarves). Agradecemos a **techjarves** su valiosa contribución al código abierto.

* **Proyecto original:** [techjarves/Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)
* **Esta versión:** interfaz en turco, descargas de modelos optimizadas, mejor gestión de modelos con un clic y compatibilidad con más plataformas.

---

## <a id="iletisim"></a> 📢 Contacto y comunidad

* 📺 **Nuestro canal de YouTube:** [Derine Dalıyoruz: Yapay Zeka (DD:YZ)](https://www.youtube.com/@derinedaliyoruzyapayzeka)
* 📧 **Correo electrónico:** [divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)

Si te gusta el proyecto, puedes apoyarnos con una **⭐ estrella** en GitHub y suscribiéndote a nuestro canal de YouTube.
