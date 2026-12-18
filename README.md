# 🎵 ACE Music V1 Flash (Text-to-Music) in Google Colab

This repository provides a ready-to-use Google Colab notebook for running **ACE Music V1 Flash** powered by ComfyUI. Using the all-in-one `ace_music_v1_flash_int8_convrot.safetensors` checkpoint (6.92 GB) optimized for free 15 GB T4 GPUs, you can generate complete vocal songs across **30 languages** or pure **instrumental tracks** up to 600 seconds long in just 15 steps—complete with inline audio playback and automatic MP3, FLAC, or Opus downloads.

**🎥 Watch the Tutorial:** [How to Use](https://www.youtube.com/watch?v=NnWrwzJtqBs)

**🚀 Run in Colab:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1RT--TVAtzeVuvhhgFI4e4bXSPu9VKeLr?usp=sharing)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salman02-12/ACE-Music-V1-Flash-in-Google-Colab/blob/main/ACE_Music_V1_Flash_CoinNoin.ipynb)
[![Get Pro](https://img.shields.io/badge/Get%20Pro-PayPal-blue?logo=paypal)](https://www.paypal.com/ncp/payment/P4QF4KJLYU3KA)

---
<img src="./thumbnail.png" width="100%" />

## ✨ Features Supported in this Notebook

This notebook packages the complete ACE Music V1 Flash ComfyUI workflow into 3 automated cells:

1. **⚙️ Setup Environment**: Automatically installs the latest ComfyUI, `aria2`, `ffmpeg`, `uv`, and `xformers` optimized for Google Colab T4 GPUs.
2. **📥 All-in-One Model Downloader**: Uses Aria2c to rapidly fetch the single `ace_music_v1_flash_int8_convrot.safetensors` (6.92 GB) checkpoint from `Comfy-Org/ACE-Music-V1-Flash`—no separate text encoder or VAE downloads needed.
3. **🎼 Fast Text-to-Music Generation (Cell 3)**:
   * **30 Supported Languages:** English, Chinese, Japanese, Korean, Spanish, Portuguese, French, German, Russian, Italian, Thai, Vietnamese, Indonesian, Swedish, Polish, Malay, Ukrainian, Romanian, Tagalog, Hungarian, Turkish, Danish, Czech, Hindi, Dutch, Serbian, Afrikaans, Bulgarian, Norwegian, and Greek.
   * **Vocal & Instrumental Modes:** Write structured lyrics with section tags (like `[Verse 1]` and `[Chorus]`), upload a `.txt` / `.lrc` / `.md` lyrics file via `UPLOAD_LYRICS_FILE`, or leave `LYRICS` empty (`""`) for an instrumental track. *(Note: Text-to-Music only; reference audio is not used.)*
   * **Smart Musical Planning & Duration Control:** Uses `AceMusicFlashGenerateABC` to plan song structure automatically, with `MAX_DURATION` configurable from `10` to `600` seconds (the model naturally wraps up the song within your ceiling) and automatic 4096-character limit protection.
   * **Fast 15-Step Sampling:** Defaults to `STEPS = 15`, `CFG = 1.0`, `ab3` sampler, and `simple` scheduler on a `--lowvram` ComfyUI backend for smooth T4 execution.
   * **Studio Audio Formats & Auto-Download:** Export in `mp3 (V0)`, `mp3 (320k)`, `flac (Lossless)`, or `opus (128k)`, preview directly in Colab, and automatically download finished songs to your device.

## 🛠️ How to Use

1. Click the **Open in Colab** badge above.
2. Go to **Runtime > Change runtime type** in the top menu and ensure **T4 GPU** is selected.
3. Run **Cell 1 (Setup Environment)** to install ComfyUI, `ffmpeg`, and all required dependencies.
4. Run **Cell 2 (Download Model)** to download the all-in-one `ace_music_v1_flash_int8_convrot.safetensors` checkpoint (6.92 GB).
5. Go to **Cell 3 (Generate Music)**:
   * Enter your musical description in `CAPTION` (required—include genre, instruments, BPM, mood, and vocal style/language).
   * Type your lyrics in `LYRICS` using `\n` for line breaks, check `UPLOAD_LYRICS_FILE` to upload a `.txt` lyrics file, or leave `LYRICS` blank (`""`) for an instrumental track.
   * Adjust `MAX_DURATION` (10–600 seconds) and leave `SEED` at `0` for a random song every run.
   * Keep the default sampler settings (`STEPS = 15`, `CFG = 1.0`, `ab3`, `simple`), pick your preferred `OUTPUT_FORMAT`, and keep `AUTO_DOWNLOAD` checked.
   * Click **Play** and wait for your song to compose, play inline, and download automatically!

## 🤝 Credits

* **Notebook Creator:** [@CoinNoin](https://www.youtube.com/@CoinNoin)
* **Base Model:** [Comfy-Org / ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash)
* **Core Engine:** [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
