[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · **Português (Brasil)** · [Bahasa Indonesia](README.id.md) · [हिन्दी](README.hi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# Sansürsüz Lokal AI Stüdyosu - DD:YZ

<p align="center">
  <img src="logo.png" alt="Sansürsüz Lokal AI Stüdyosu - DD:YZ logo" width="180" />
</p>

<p align="center">
  <strong>Estúdio de IA totalmente portátil e 100% local para Windows, Linux e macOS, que não exige instalação separada: Stable Diffusion (geração de imagens), LLMs (chat com IA), Whisper (fala para texto) e Kokoro (texto para fala). Funciona com aceleração de GPU NVIDIA/AMD/Intel e Apple Silicon.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Offline-100%25-green?style=for-the-badge&logo=offline" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <a href="https://youtu.be/iykgwvycFio">📺 Assista ao vídeo de instalação e apresentação (canal DD:YZ, em turco)</a>
</p>

> ℹ️ A interface do aplicativo está em turco. Os nomes dos menus aparecem abaixo em turco, com o significado entre parênteses.

> [!IMPORTANT]
> ### ⚠️ Atualização rápida para quem já tinha baixado (25 de outubro de 2026)
> **Se você baixou o projeto depois de 25 de outubro de 2026, ignore esta parte; você já tem a versão mais recente e corrigida.**
>
> Se você baixou **antes de 25 de outubro de 2026**, siga estas **3 etapas fáceis** para receber as correções de segurança do Node.js (CVE-2026-111497, CVE-2026-105482 etc.) e do servidor *(seus modelos de IA e resultados não são apagados)*:
>
> 1. **Atualize os arquivos:** execute `git pull` ou baixe o novo código do GitHub e copie por cima da sua pasta atual.
> 2. **Apague a pasta antiga do Node.js:**
>    * **Windows:** apague a pasta `app/tools/node-win`.
>    * **Linux:** apague a pasta `app/tools/node-linux`.
>    * **macOS:** apague a pasta `app/tools/node-mac`.
> 3. **Inicie o projeto:** execute `windows.bat` (ou `linux.sh` / `mac.sh`). Ele percebe a pasta que falta e baixa automaticamente a versão corrigida **Node.js v22.23.4 LTS**.

---

## 📑 Conteúdo

* [O que é o Sansürsüz Lokal AI Stüdyosu?](#nedir)
* [Principais recursos](#ozellikler)
* [Aviso de segurança e atualização (25 de outubro de 2026)](#guvenlik)
* [Áreas de trabalho e arquitetura dos motores](#mimari)
* [Modelos compatíveis](#modeller)
* [Estrutura de pastas](#yapi)
* [Primeiros passos (instalação e execução)](#baslarken)
  * [Instalação no Windows](#windows-kurulumu)
  * [Instalação no Linux](#linux-kurulumu)
  * [Instalação no macOS](#macos-kurulumu)
* [Compatibilidade de hardware e aceleração](#donanim)
* [Solução de problemas e perguntas frequentes](#sss)
* [Compilar do código-fonte (avançado)](#derleme)
* [Licença](#lisans)
* [Agradecimentos](#tesekkur)
* [Contato e comunidade](#iletisim)

---

## <a id="nedir"></a> 💡 O que é o Sansürsüz Lokal AI Stüdyosu?

**Sansürsüz Lokal AI Stüdyosu - DD:YZ** ("Estúdio de IA local sem censura" em turco) é uma central de IA local completa para Windows, Linux e macOS: totalmente offline, portátil e autônoma (*self-contained*). Diferente dos serviços em nuvem, roda inteiramente no seu próprio hardware, sem censura, filtro de conteúdo, rastreamento, assinatura ou login obrigatório.

Ele reúne quatro recursos principais de IA local em uma única interface de desktop fácil de usar:

1. 🎨 **Geração de imagens (Stable Diffusion):** crie e edite offline imagens de alta qualidade e sem censura com modelos `.safetensors`, `.gguf` ou `.ckpt`.
2. 💬 **Chat de texto (LLMs):** converse com privacidade e sem limites com modelos de linguagem de código aberto (formato GGUF) graças ao `llama.cpp` oficial, de alto desempenho.
3. 🎙️ **Fala para texto (Whisper STT):** transforme gravações, microfone e conversas em texto com o motor integrado `whisper.cpp`.
4. 🔊 **Texto para fala (Kokoro TTS):** ouça offline e com voz natural as respostas da IA com o modelo ONNX `Kokoro-82M`.

---

## <a id="ozellikler"></a> ✨ Principais recursos

* 🔒 **100% offline e privado:** toda a inferência de IA acontece no seu hardware. Não precisa de internet, telemetria, registro em nuvem nem chave de API.
* 📦 **Sem complicação para instalar (portátil):** não é preciso instalar Node.js, Python ou pacotes complexos no sistema. O projeto fica em uma pasta independente e roda até de um pendrive.
* ⚡ **Aceleração automática por hardware:** detecta o seu sistema e ativa NVIDIA (CUDA), AMD (ROCm / Vulkan), Intel (Vulkan / OpenVINO NPU) ou Apple Silicon (Metal).
* 📥 **Gerenciador de modelos integrado:** baixe e gerencie com um clique, dentro do aplicativo, os modelos abertos do Hugging Face.
* 📊 **Monitor de desempenho ao vivo:** acompanhe o uso de CPU, RAM, GPU e VRAM em tempo real na interface web.
* 🖼️ **Galeria local de resultados:** guarda todas as imagens geradas, os parâmetros do prompt e os metadados JSON em uma galeria organizada.

---

## <a id="guvenlik"></a> 🛡️ Aviso de segurança e atualização (25 de outubro de 2026)

Em 25 de outubro de 2026, o projeto foi revisado com base nos boletins de segurança publicados entre 21 e 25 de outubro. O Node.js portátil passou para `v22.23.4 LTS` e o `vite` para `^8.3.3`, o servidor local foi limitado a `127.0.0.1` e protegido contra path traversal, e a busca na web foi reforçada contra SSRF. As falhas do PHP anunciadas na mesma semana não afetam o projeto, pois ele não contém PHP. O relatório completo está no [README em turco](README.md#guvenlik).

---

## <a id="mimari"></a> 🏗️ Áreas de trabalho e arquitetura dos motores

Para não gastar RAM nem memória de vídeo (VRAM) à toa, os motores de texto e imagem se excluem por padrão. Na interface, você alterna entre as áreas de trabalho com um clique:

* **Geração de imagens:** usa o motor otimizado `stable-diffusion.cpp`. Os modelos de imagem ficam em `app/models/`.
* **Chat de texto:** usa o motor de servidor portátil `llama.cpp`. Os modelos de linguagem (`.gguf`) ficam em `app/llm-models/`.
* **Reconhecimento de fala (Whisper):** usa o motor `whisper.cpp` para processar o microfone ou arquivos de áudio (`app/speech-models/`).
* **Respostas faladas (Kokoro TTS):** usa o runtime `kokoro-js` para transformar texto em fala natural (`app/tts-models/`).

---

## <a id="modeller"></a> 🧠 Modelos compatíveis

O aplicativo é otimizado para modelos locais de arquivo único, que os motores integrados carregam diretamente.

### Modelos de geração de imagens

| Tipo de modelo | Suporte | Local do arquivo | Observações |
| :--- | :--- | :--- | :--- |
| **Stable Diffusion 1.5 Checkpoint** | ✅ Suporte completo | `app/models/` | Máxima velocidade e compatibilidade. Usa arquivos `.safetensors` ou `.ckpt`. |
| **SDXL Checkpoint** | ✅ Suporte completo | `app/models/` | Alta resolução e qualidade. Exige mais VRAM que o SD 1.5. |
| **GGUF de SD/SDXL em arquivo único** | ⚠️ Limitado | `app/models/` | Só são aceitos checkpoints GGUF empacotados em um único arquivo independente. |
| **Modelos de imagem OpenVINO** | ⚡ Intel NPU | `app/openvino-models/` | Podem ser baixados no Model Yöneticisi (Gerenciador de modelos) após a instalação da NPU Intel Core Ultra. |
| **Modelos de imagem CoreML** | 🍎 Apple Silicon | `app/models/` | Roda no macOS com Apple Silicon e otimização CoreML. |
| **Flux, Hunyuan, Wan, Z-Image em vários arquivos** | ❌ Sem suporte | - | Fluxos complexos que exigem arquivos separados de difusão, VAE e text-encoder não podem ser carregados com um clique. |
| **LoRA / ControlNet / VAE avulso** | ❌ Sem suporte | - | Componentes auxiliares não podem ser iniciados como modelos independentes. |

#### Alguns modelos de imagem recomendados no gerenciador de modelos:

| Modelo | Arquivo | Arquitetura | Tamanho | Uso recomendado |
| :--- | :--- | :--- | :--- | :--- |
| **Juggernaut XL v9 Lightning** | `Juggernaut_RunDiffusionPhoto2_Lightning_4Steps.safetensors` | SDXL | 6.6 GB | Retratos e paisagens fotorrealistas de alta qualidade (rápido, 4-8 passos). |
| **DreamShaper XL Lightning** | `DreamShaperXL_Lightning.safetensors` | SDXL | 6.6 GB | Ilustração, arte digital, fantasia e resultados em estilo render 3D. |
| **DreamShaper 8** | `DreamShaper_8_pruned.safetensors` | SD 1.5 | 2.1 GB | Geração rápida de uso geral e com pouca memória para GPUs de entrada e intermediárias. |
| **CyberRealistic V8** | `CyberRealistic_V8_FP16.safetensors` | SD 1.5 | 2.0 GB | Modelo SD 1.5 leve para pessoas e ambientes realistas. |
| **Rev Animated** | `rev-animated-v1-2-2.safetensors` | SD 1.5 | 2.0 GB | Imagens em estilo anime, desenho estilizado e animação. |

---

### Modelos de texto, reconhecimento e síntese de fala

| Área de trabalho | Formatos aceitos | Local do arquivo | Observações |
| :--- | :--- | :--- | :--- |
| **Chat de texto (LLM)** | `.gguf` (llama.cpp) | `app/llm-models/` | Todos os modelos de linguagem abertos no formato GGUF: Qwen 2.5, Llama 3, Mistral, Gemma etc. Para visão, é possível adicionar um arquivo `mmproj` compatível. |
| **Fala para texto (STT)** | whisper.cpp `.bin` | `app/speech-models/` | Modelos Whisper no formato GGML (`base`, `small`, `medium` etc.). |
| **Texto para fala (TTS)** | `.json` e pesos do Kokoro | `app/tts-models/` | Fala natural com o runtime Kokoro integrado. Não há voz em turco. |

---

## <a id="yapi"></a> 📁 Estrutura de pastas

```text
SansursuzLokalAIStudyosu-DDYZ/
├── windows.bat                # Inicializador para Windows (abra com clique duplo)
├── linux.sh                   # Inicializador para Linux (execute no terminal)
├── mac.sh                     # Inicializador para macOS (execute no terminal)
├── LICENSE                    # Licença de código aberto MIT
├── README.md                  # Documentação detalhada em turco
├── scripts/
│   ├── setup/                 # Scripts de instalação automática por plataforma
│   ├── reset/                 # Ferramentas de instalação limpa e redefinição
│   ├── server/                # Servidor web local Node.js e gerenciador de processos
│   └── build/                 # Auxiliares opcionais para compilar do código-fonte
└── app/
    ├── frontend/              # Código-fonte da interface web (React + Vite)
    ├── models/                # Modelos de imagem (.safetensors, .ckpt)
    ├── llm-models/            # Modelos de linguagem (.gguf)
    ├── speech-models/         # Modelos de fala Whisper (.bin)
    ├── tts-models/            # Modelos de voz Kokoro
    └── outputs/               # Imagens geradas e seus parâmetros
```

---

## <a id="baslarken"></a> 🚀 Primeiros passos (instalação e execução)

Verifique se há um navegador moderno instalado (Chrome, Edge, Brave, Firefox etc.) e siga as etapas do seu sistema operacional:

### <a id="windows-kurulumu"></a> 🪟 Instalação no Windows

1. **Inicie:** clique duas vezes em `windows.bat`.
   > *Na primeira execução, o script baixa e configura automaticamente o ambiente Node.js portátil e os motores de GPU/CPU adequados ao seu sistema.*
2. **Adicione modelos:** coloque os modelos baixados nas pastas correspondentes ou baixe-os com um clique na aba **Model Yöneticisi** (Gerenciador de modelos).
3. **Comece a usar:** `http://localhost:1420` abre automaticamente no navegador.

---

### <a id="linux-kurulumu"></a> 🐧 Instalação no Linux

#### 1. Instalação padrão e execução pelo terminal
Para instalar pelo terminal em Ubuntu, Debian, Fedora, Arch, Linux Mint e distribuições semelhantes:

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
   cd SansursuzLokalAIStudyosu-DDYZ
   ```

2. **Dê permissão de execução:**
   ```bash
   chmod +x linux.sh scripts/setup/*.sh
   ```

3. **Inicie o aplicativo:**
   ```bash
   ./linux.sh
   ```
   > [!NOTE]
   > **Primeira execução:** o script instala em `app/` o ambiente Node.js portátil para Linux e os motores de GPU/CPU, e abre o navegador.
   > - **Usuários NVIDIA:** a aceleração CUDA é detectada ou instalada automaticamente.
   > - **GPU AMD Radeon:** execute `./linux.sh --max-perf` para adicionar suporte a ROCm.
   > - **Intel Core Ultra NPU:** use `./linux.sh --setup-openvino` para suporte a OpenVINO NPU.

4. **Carregue modelos:** baixe-os com um clique na aba **Model Yöneticisi** (Gerenciador de modelos) ou mova os seus para `app/models/` ou `app/llm-models/`.

#### 2. Instalação em pendrive / disco externo (uso portátil)
O projeto é **100% autônomo (self-contained)**: não instala nenhum pacote global no sistema operacional. Motores, configurações e modelos ficam na própria pasta do projeto (`app/`). Assim, você pode usar o estúdio direto de um pendrive ou SSD externo.

* **⚠️ Formato do sistema de arquivos USB (importante):**
  * **Não use FAT32:** o FAT32 não aceita arquivos únicos com **mais de 4 GB**. Modelos de IA costumam ter 4-8 GB ou mais, então o download pararia no meio.
  * **Formatos recomendados:** **exFAT** ou **NTFS** para usar no Windows e no Linux, **ext4** se você usa apenas Linux (recomendamos USB 3.0+ ou SSD externo).

* **Execução pelo USB, passo a passo:**
  1. Conecte o pendrive e entre na pasta dele pelo terminal:
     ```bash
     cd /media/$USER/USB_DISKINIZIN_ADI/
     ```
  2. Clone o projeto diretamente no pendrive:
     ```bash
     git clone https://github.com/DDYapayZeka/SansursuzLokalAIStudyosu-DDYZ.git
     cd SansursuzLokalAIStudyosu-DDYZ
     ```
  3. Inicie:
     ```bash
     bash linux.sh
     ```
     > [!TIP]
     > **Se aparecer erro de permissão:** algumas distribuições Linux montam discos USB externos com a opção `noexec` por segurança. Se `./linux.sh` for recusado, inicie com `bash linux.sh`.

---

### <a id="macos-kurulumu"></a> 🍏 Instalação no macOS

1. **Dê permissão de execução:** abra o terminal e execute na pasta do projeto:
   ```bash
   chmod +x mac.sh
   ```
2. **Inicie:**
   ```bash
   ./mac.sh
   ```
   > O motor pré-compilado para macOS é otimizado para **Apple Silicon (M1, M2, M3, M4 ou mais recente)** e usa a aceleração de GPU **Metal**.
3. **Comece a usar:** abra `http://localhost:1420` no navegador.

---

## <a id="donanim"></a> 🖥️ Compatibilidade de hardware e aceleração

### Hardware compatível no Windows

| Placa de vídeo / hardware | Tecnologia | Aceleração | Observações |
| :--- | :--- | :--- | :--- |
| **NVIDIA RTX / GTX** | CUDA | 🟢 Hardware nativo | Máximo desempenho com otimizações CUDA 12 (`sd-cuda.exe`). |
| **AMD Radeon** | Vulkan | 🟢 Hardware nativo | Alto desempenho com aceleração pela API Vulkan (`sd-vulkan.exe`). |
| **Intel Arc / Iris Xe** | Vulkan | 🟢 Hardware nativo | As GPUs Intel usam aceleração Vulkan. |
| **Vídeo integrado / somente CPU** | CPU | 🟡 Modo CPU | Roda nos núcleos da CPU sem aceleração por hardware (mais lento). |

### Hardware compatível no Linux

| Placa de vídeo / hardware | Motor principal | Motor alternativo | Observações |
| :--- | :--- | :--- | :--- |
| **NVIDIA** | CUDA / Vulkan | Vulkan / CPU | Placas NVIDIA são detectadas automaticamente. Instala o binário CUDA pronto ou compila do código-fonte. |
| **AMD Radeon** | ROCm | Vulkan | Oferece o melhor desempenho em AMD se os drivers ROCm estiverem instalados. |
| **Intel Arc / integrada** | Vulkan | CPU | Suporte a vários fabricantes pela API Vulkan. |
| **Intel Core Ultra NPU** | OpenVINO NPU | CPU | Exige o driver Intel NPU para Linux, kernel 6.6+ e `./linux.sh --setup-openvino`. |
| **Somente CPU** | CPU | - | Roda no processador em todos os sistemas. |

### Hardware compatível no macOS

| Arquitetura | Aceleração principal | Observações |
| :--- | :--- | :--- |
| **Apple Silicon (M1 - M4)** | Metal GPU / Neural Engine | Excelente eficiência de memória e GPU com o motor oficial ARM64. |

---

## <a id="sss"></a> ❓ Solução de problemas e perguntas frequentes

* **Redefinir e reparar o ambiente:**  
  Se algum componente foi baixado incompleto ou se você quer limpar o ambiente, execute `scripts/reset/reset.ps1` (Windows) ou `scripts/reset/reset.sh` (Linux/macOS). Isso **não** apaga seus modelos nem as imagens geradas; apenas renova os motores e o cache.

* **Erro `GLIBC_2.38 not found` no Linux:**  
  Os motores pré-compilados para Linux precisam das bibliotecas modernas `glibc 2.38+` (Ubuntu 24.04, Fedora 40+, Mint 22 etc.). Em uma distribuição mais antiga, atualize o sistema operacional ou compile os motores do código-fonte.

* **Conflito de porta (porta ocupada):**  
  A interface web usa a porta `1420` por padrão. Se ela estiver ocupada, o sistema procura automaticamente a próxima porta livre.

* **Escolha entre duas GPUs / vídeo integrado no Linux:**  
  Em notebooks Linux com duas placas de vídeo, inicie o aplicativo assim para forçar o motor Vulkan a usar a placa dedicada:  
  `SD_VULKAN_DEVICE=vulkan1 ./linux.sh`

* **Erro `0xC0000135` (DLL ausente) no Windows:**  
  Indica que falta no sistema o driver de vídeo necessário ou o runtime Vulkan/CUDA. Atualize o driver de vídeo (NVIDIA Game Ready / AMD Adrenalin).

---

## <a id="derleme"></a> 🛠️ Compilar do código-fonte (avançado)

Se você usa uma distribuição Linux antiga ou um hardware especial, pode compilar os motores do zero no seu próprio sistema:

### Requisitos
* `git`, `cmake`, `make` (ou `ninja`) e um compilador C++17 moderno (`g++` / `clang++`).
* **Para CUDA:** NVIDIA CUDA Toolkit (`nvcc`).
* **Para Vulkan:** Vulkan SDK e o pacote `glslc`.

### Etapas de compilação:
```bash
# 1. Clone o repositório de origem
git clone https://github.com/leejet/stable-diffusion.cpp.git
cd stable-diffusion.cpp
mkdir build && cd build

# 2. Configure de acordo com o seu hardware (escolha uma opção):
# CUDA (NVIDIA):
cmake .. -DSD_CUDA=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# Vulkan (AMD / Intel):
cmake .. -DSD_VULKAN=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# macOS Metal:
cmake .. -DSD_METAL=ON -DSD_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release

# 3. Inicie a compilação
cmake --build . --config Release -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)

# 4. Copie os binários gerados para a pasta correspondente do projeto
cp bin/sd* /yol/SansursuzLokalAIStudyosu-DDYZ/app/backend/linux/vulkan/sd-vulkan
```

---

## <a id="lisans"></a> 📜 Licença

Este projeto é distribuído sob a **[licença MIT](LICENSE)**. Os projetos `stable-diffusion.cpp` e `llama.cpp` usados nele têm suas próprias licenças de código aberto (MIT). Os modelos de IA que você baixar seguem seus próprios termos de uso.

---

## <a id="tesekkur"></a> 🤝 Agradecimentos

Este projeto é uma versão reestruturada, traduzida para o turco e ampliada com novos recursos do projeto original **[Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)**, desenvolvido por [techjarves](https://github.com/techjarves). Agradecemos a **techjarves** por essa valiosa contribuição ao código aberto.

* **Projeto original:** [techjarves/Uncensored-Local-Studio](https://github.com/techjarves/Uncensored-Local-Studio)
* **Esta versão:** interface em turco, downloads de modelos otimizados, melhor gerenciamento de modelos com um clique e suporte a mais plataformas.

---

## <a id="iletisim"></a> 📢 Contato e comunidade

* 📺 **Nosso canal no YouTube:** [Derine Dalıyoruz: Yapay Zeka (DD:YZ)](https://www.youtube.com/@derinedaliyoruzyapayzeka)
* 📧 **E-mail:** [divingdeep.ai.tr@gmail.com](mailto:divingdeep.ai.tr@gmail.com)

Se você gostou do projeto, apoie com uma **⭐ estrela** no GitHub e inscreva-se no nosso canal do YouTube!
