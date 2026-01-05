# LocalizedAIVideoGeneratorNoGuardrails

# Local AI Video Generation Guide: Uncensored Wan 2.2 Remix

This guide details how to set up a high-performance, locally hosted AI video generation station using **ComfyUI**. This setup is designed for **total control** (no API guardrails), privacy, and stability on NVIDIA hardware (specifically optimized for RTX 40-series cards with 16GB+ VRAM).

**Core Philosophy:** * **Offline First:** No data leaves your machine.
* **No Guardrails:** Uses "Remix" models and specific Text Encoders that bypass standard safety filters.
* **Stability:** Uses the standard Python 3.11/3.12 environment to ensure audio and speed tools function correctly.

---

## 🛑 Critical Warning: Version Matters
Do **NOT** download the "Nightly" or "Pre-release" versions of ComfyUI that bundle **Python 3.13**. 
* **The Problem:** Python 3.13 is too new; essential libraries for Sound (`torchaudio`) and Speed (`xformers`) do not support it yet.
* **The Fix:** Stick to the **Stable Release (cu126)** which uses Python 3.11 or 3.12.

---

## 🛠️ Prerequisites
1.  **NVIDIA GPU:** RTX 3090/4090 or **RTX 4080 Super** (16GB VRAM recommended).
2.  **Storage:** Secondary SSD with at least **100GB free** (Models are massive).
3.  **OS:** Windows 10/11.

---

## 🚀 Step 1: Install the Correct ComfyUI Version
1.  Go to the [ComfyUI Releases Page](https://github.com/comfyanonymous/ComfyUI/releases).
2.  Look for the latest **Stable** release (e.g., v0.7.0).
3.  Download the file specifically named:  
    `ComfyUI_windows_portable_nvidia_cu126.7z`
    *(Do not use the nightly/preview versions).*
4.  **Extract** this folder to your secondary drive (e.g., `D:\ComfyUI`).
    * *Tip:* Avoid "Program Files" or your Desktop to prevent Windows permission issues.

---

## 🧠 Step 2: Download the "Uncensored" Models
To remove guardrails, you must use specific model files. Standard models will refuse prompts; "Remix" models will not.

### 1. The Diffusion Models (The Brain)
Wan 2.2 uses a "Mixture of Experts" (MoE). You need **both** the High and Low context files. Use the **FP8** versions to fit them into 16GB VRAM.
* **Download:** [Wan 2.2 Remix I2V (High Lighting) FP8](https://huggingface.co/FX-FeiHou/wan2.2-Remix)
* **Download:** [Wan 2.2 Remix I2V (Low Lighting) FP8](https://huggingface.co/FX-FeiHou/wan2.2-Remix)
* **Location:** `ComfyUI\models\diffusion_models\`

### 2. The Text Encoder (The Unfiltered Translator)
This is crucial. Standard encoders filter out explicit text. You need the **UMT5-XXL** encoder that preserves all tokens.
* **Download:** `nsfw_wan_umt5-xxl_fp8_scaled.safetensors`
* **Location:** `ComfyUI\models\text_encoders\`

### 3. The VAE (The Visual Decoder)
Even for Wan 2.2, you must use the **2.1 VAE** for the 14B models.
* **Download:** `wan_2.1_vae.safetensors`
* **Location:** `ComfyUI\models\vae\`

---

## ⚙️ Step 3: Install ComfyUI Manager
The portable version does not include the Manager by default. You must install it to manage plugins easily.

1.  Navigate to: `D:\ComfyUI\ComfyUI\custom_nodes\`
2.  Type `cmd` in the address bar to open a terminal.
3.  Run this command:
    ```bash
    git clone [https://github.com/ltdrdata/ComfyUI-Manager.git](https://github.com/ltdrdata/ComfyUI-Manager.git)
    ```
4.  Restart ComfyUI (`run_nvidia_gpu.bat`).

---

## 📦 Step 4: Install Required Nodes
If the "Install Missing Nodes" button fails (common with new setups), manually install the core engine components via the Manager's **"Install via Git URL"** feature, or by running these commands inside your `custom_nodes` folder:

```bash
# The Main Engine
git clone [https://github.com/kijai/ComfyUI-WanVideoWrapper.git](https://github.com/kijai/ComfyUI-WanVideoWrapper.git)

# Helper Tools
git clone [https://github.com/kijai/ComfyUI-KJNodes.git](https://github.com/kijai/ComfyUI-KJNodes.git)

# Video Frame Interpolation (Smoothness)
git clone [https://github.com/Fannovel16/ComfyUI-Frame-Interpolation.git](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation.git)

# Logic & Math
git clone [https://github.com/yolain/ComfyUI-Easy-Use.git](https://github.com/yolain/ComfyUI-Easy-Use.git)
git clone [https://github.com/pythongosssss/ComfyUI-Custom-Scripts.git](https://github.com/pythongosssss/ComfyUI-Custom-Scripts.git)
