# Install guide

This gets the i2 interactive Creative Hub (1.29.0) running against your own ComfyUI. Plan on about an hour, most of it downloading models. You only need the models for the tools you use. **Settings › Downloads › Find what's missing** lists what your active tools still need and downloads it for you; every tool's **Check my install** does the same for that tool.

## 1. What you need

- Windows or Linux with an **NVIDIA GPU**. The hub was built on an RTX 3070 Ti (8GB) with 32GB of RAM. 8GB runs most tools; video and 3D are happier with 12GB or more.
- **ComfyUI 0.40 or newer** (portable, desktop or a git install). 0.37 is the minimum for Qwen Image 2.1; older versions lose a few tools, and the hub's front page names which.
- **Chrome or Edge.**
- Optional: **LM Studio** for the Agent, Night Shift, Enhance, Variations and Breed.
- Optional: a **Polyend Tracker running i2 DECK**, to drive the hub over USB MIDI. Setup and the full map: [MIDI.md](MIDI.md).

## 2. Start ComfyUI so the hub can reach it

The hub runs in your browser, so ComfyUI has to allow it in. Add `--enable-cors-header` to the way you start ComfyUI:

- **Portable (Windows):** edit `run_nvidia_gpu.bat` and add it to the end of the `python` line:
  `.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --enable-cors-header`
- **Git install:** `python main.py --enable-cors-header`
- **ComfyUI Desktop:** Settings › Server-Config › add `--enable-cors-header` under extra launch arguments, then restart.

Also useful: `--preview-method auto` shows step previews in the hub's monitor while a render runs.

## 3. Open the hub and link it

1. Download `i2-creative-hub.html` and double-click it (or drag it into Chrome or Edge).
2. Click **OFFLINE** at the top right. The default address is `http://127.0.0.1:8188`; change it if your ComfyUI runs elsewhere, then link.
3. The front page now shows your ComfyUI version and whether anything needs updating.
4. Optional: in **MENU › Settings**, paste your ComfyUI output folder (for example `D:/ComfyUI/output`). The World Builder XML export uses it so Premiere and Resolve find the clips without relinking.

## 4. Node packs

Most tools use only nodes that ship with ComfyUI. These need a custom node pack. With [ComfyUI Manager](https://github.com/Comfy-Org/ComfyUI-Manager) installed (3.x, or 4.x; newer ComfyUI ships it behind `--enable-manager`), press **Install** next to a missing pack anywhere in the hub, then **Restart ComfyUI** in the Downloads box at the bottom left. Without the Manager, install them by hand (search the name in ComfyUI Manager, or clone the GitHub link) and press **Re-check install** in Settings.

ComfyUI Manager only installs packs from its own list at its default security level. For a pack that isn't in it (like the Spectrum speed-up), the hub gives you the link to paste into Manager › Install via Git URL.

| Pack (search in ComfyUI Manager) | Needed for | Notes |
| --- | --- | --- |
| **ComfyUI Nvidia VFX Nodes** | RTX Fast Upscale, RTX Video Finish | Needs an RTX card and a CUDA 13 build of PyTorch. Frame generation needs an RTX 40-series or newer. |
| **WAS Node Suite** | Finish (bloom, grain, chromatic aberration, levels) | |
| **Radiance** | Finish (grade, white balance, film grain) | |
| **ComfyUI-Spectrum-MiniMax-H3** (optional) | MiniMax H3 speed-up switch | About 30% faster H3. The switch appears in More settings once it's installed. [GitHub](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3) |
| **ReActor** | Face Swap (off by default) | |
| Tripo, Sharp and GeomPack nodes | Gaussian Splats (off by default) | Use ComfyUI Manager › Install Missing Custom Nodes on the template. |
| Searge and Qwen multi-angle camera nodes | Camera Angle (off by default) | Same as above. |
| **ComfyUI-i2-Roto** | Roto | [GitHub](https://github.com/i2interactive/ComfyUI-i2-Roto). If Manager doesn't list it yet, use Manager › Install via Git URL. |
| **ComfyUI-i2-Cutter** | Cutter | [GitHub](https://github.com/i2interactive/ComfyUI-i2-Cutter). Same as above. CLIP matching downloads `openai/clip-vit-large-patch14` (about 1.7 GB) the first time. |
| **ComfyUI-Qwen-TTS** (flybirdxx) | MICRODRAMA's narrator | [GitHub](https://github.com/flybirdxx/ComfyUI-Qwen-TTS). Keep transformers below 5.0. The 1.7B VoiceDesign model downloads to `models/qwen-tts` on first use. |

If a tool needs a node you don't have, the hub stops before anything is queued and names the missing node.

## 5. Models

**The quick way:** press **Download** next to a missing file (or **Download all**). The first time, Chrome or Edge asks you to pick a folder: choose ComfyUI's `models` folder (picking the ComfyUI folder itself works too). Each file is saved straight into the right subfolder, with progress in the Downloads box at the bottom left, and the hub picks it up as soon as it finishes; ComfyUI doesn't need a restart. A half-finished download never leaves a broken file behind. Files that ComfyUI Manager has in its own list can also download through the Manager when no folder is linked, which is handy when ComfyUI runs on another machine.

**By hand:** press **browser ↓** (or use the links below), then put each file in the folder shown, inside your ComfyUI folder (for example `ComfyUI/models/diffusion_models`). After adding files, press **Re-check install** in Settings (or reconnect) and they show up.

A few files need a sign-in or a licence click on Hugging Face first; Download says so, and **browser ↓** opens the page.

Most links go to the official Comfy-Org repackaged files. Where a tool offers variants (bf16 or int8, for example), you only need the one you pick.

### Starter tools

| File | Put it in | Needed for | Get it |
| --- | --- | --- | --- |
| `birefnet.safetensors` | `models/background_removal` | 3D Model; Background Remover | [download](https://huggingface.co/Comfy-Org/BiRefNet/resolve/main/background_removal/birefnet.safetensors) |
| `sam3.1_multiplex_fp16.safetensors` | `models/checkpoints` | Motion Capture | [download](https://huggingface.co/Comfy-Org/sam3.1/resolve/main/checkpoints/sam3.1_multiplex_fp16.safetensors) |
| `sdpose_wholebody_fp16.safetensors` | `models/checkpoints` | Image Maps (only with Pose); MiniMax H3 (only with Follow motion) | [download](https://huggingface.co/Comfy-Org/SDPose/resolve/main/checkpoints/sdpose_wholebody_fp16.safetensors) |
| `stable_audio_3_medium_base.safetensors` | `models/checkpoints` | Stable Audio 3 | [download](https://huggingface.co/Comfy-Org/stable-audio-3/resolve/main/checkpoints/stable_audio_3_medium_base.safetensors) |
| `yue2_3b_int8_convrot.safetensors` | `models/checkpoints` | Music | [download](https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors) |
| `dino_v3_L_naf_fp32.safetensors` | `models/clip_vision` | 3D Model | [download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/clip_vision/dino_v3_L_naf_fp32.safetensors) |
| `sam_3d_body_dinov3_bf16.safetensors` | `models/detection` | Motion Capture | [download](https://huggingface.co/Comfy-Org/sam-3d-body/resolve/main/detection/sam_3d_body_dinov3_bf16.safetensors) |
| `acestep_v1.5_turbo.safetensors` | `models/diffusion_models` | Music (only with Quick (ACE-Step)) | [download](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/diffusion_models/acestep_v1.5_turbo.safetensors) |
| `fastvideo_fasth3_8step_v2_pruned_int8_convrot.safetensors` | `models/diffusion_models` | MiniMax H3 (only with Fast) | [download](https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy/resolve/main/diffusion_models/fastvideo_fasth3_8step_v2_pruned_int8_convrot.safetensors) |
| `krea2_turbo_fp8_scaled.safetensors` | `models/diffusion_models` | Krea 2 Turbo | [download](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_fp8_scaled.safetensors) |
| `krea2_turbo_int8_convrot.safetensors` | `models/diffusion_models` | Krea 2 Turbo (only with int8 (low VRAM)) | [download](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/diffusion_models/krea2_turbo_int8_convrot.safetensors) |
| `minimax_h3_fl2va_pruned_int8_convrot.safetensors` | `models/diffusion_models` | MiniMax H3 | [download](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors) |
| `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | `models/diffusion_models` | MiniMax H3 (only with Follow motion, From references) | [download](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) |
| `pixal3d_int8_convrot.safetensors` | `models/diffusion_models` | 3D Model | [download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/diffusion_models/pixal3d_int8_convrot.safetensors) |
| `pixal3d_multiview_int8_convrot.safetensors` | `models/diffusion_models` | 3D Model (only with Turnaround sheet) | [download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/diffusion_models/pixal3d_multiview_int8_convrot.safetensors) |
| `qwen_image_2.1_int8_convrot.safetensors` | `models/diffusion_models` | Qwen Image 2.1 | [download](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_int8_convrot.safetensors) |
| `qwen_image_edit_2509_int8_convrot.safetensors` | `models/diffusion_models` | Image Maps; Materials | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/diffusion_models/qwen_image_edit_2509_int8_convrot.safetensors) |
| `rt_detr_v4-x-hgnet_fp32.safetensors` | `models/diffusion_models` | Image Maps (only with Pose); MiniMax H3 (only with Follow motion); Motion Capture | [download](https://huggingface.co/Comfy-Org/SDPose/resolve/main/diffusion_models/rt_detr_v4-x-hgnet_fp32.safetensors) |
| `seedvr2_3b_int8_convrot.safetensors` | `models/diffusion_models` | SeedVR2 Upscale; Video Upscale (only with AI detail (SeedVR2)) | [download](https://huggingface.co/Comfy-Org/SeedVR2/resolve/main/diffusion_models/seedvr2_3b_int8_convrot.safetensors) |
| `z_image_turbo_bf16.safetensors` | `models/diffusion_models` | Composition & Style; Creative Upscale; Z-Image Turbo | [download](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/diffusion_models/z_image_turbo_bf16.safetensors) |
| `z_image_turbo_int8_convrot.safetensors` | `models/diffusion_models` | Z-Image Turbo (only with int8 (low VRAM)) | [download](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/diffusion_models/z_image_turbo_int8_convrot.safetensors) |
| `marigold_v2_albedo_conditioning.safetensors` | `models/embeddings` | Image Maps (only with Albedo (true color)); Materials | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/embeddings/marigold_v2_albedo_conditioning.safetensors) |
| `marigold_v2_depth_conditioning.safetensors` | `models/embeddings` | Image Maps; Materials | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/embeddings/marigold_v2_depth_conditioning.safetensors) |
| `marigold_v2_normals_conditioning.safetensors` | `models/embeddings` | Image Maps (only with Surface normals); Materials | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/embeddings/marigold_v2_normals_conditioning.safetensors) |
| `moge_2_vitl_normal_fp16.safetensors` | `models/geometry_estimation` | 3D Model; Motion Capture | [download](https://huggingface.co/Comfy-Org/MoGe/resolve/main/geometry_estimation/moge_2_vitl_normal_fp16.safetensors) |
| `marigold_v2_albedo.safetensors` | `models/loras` | Image Maps (only with Albedo (true color)) | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/loras/marigold_v2_albedo.safetensors) |
| `marigold_v2_depth_log_stage2.safetensors` | `models/loras` | Image Maps | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/loras/marigold_v2_depth_log_stage2.safetensors) |
| `marigold_v2_normals.safetensors` | `models/loras` | Image Maps (only with Surface normals) | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/loras/marigold_v2_normals.safetensors) |
| `minimax_h3_fun_controlnet_union_pruned_int8_convrot.safetensors` | `models/model_patches` | MiniMax H3 (only with Follow motion) | [download](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/model_patches/minimax_h3_fun_controlnet_union_pruned_int8_convrot.safetensors) |
| `Z-Image-Turbo-Fun-Controlnet-Union.safetensors` | `models/model_patches` | Composition & Style | [download](https://huggingface.co/alibaba-pai/Z-Image-Turbo-Fun-Controlnet-Union/resolve/main/Z-Image-Turbo-Fun-Controlnet-Union.safetensors) |
| `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `models/text_encoders` | MiniMax H3 | [download](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) |
| `qwen3vl_4b_fp8_scaled.safetensors` | `models/text_encoders` | Krea 2 Turbo; Qwen3-VL Describe | [download](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/text_encoders/qwen3vl_4b_fp8_scaled.safetensors) |
| `qwen3vl_8b_int8_convrot.safetensors` | `models/text_encoders` | Qwen Image 2.1 | [download](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) |
| `qwen_0.6b_ace15.safetensors` | `models/text_encoders` | Music (only with Quick (ACE-Step)) | [download](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/text_encoders/qwen_0.6b_ace15.safetensors) |
| `qwen_3_4b.safetensors` | `models/text_encoders` | Composition & Style; Creative Upscale; Z-Image Turbo | [download](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/text_encoders/qwen_3_4b.safetensors) |
| `qwen_4b_ace15.safetensors` | `models/text_encoders` | Music (only with Quick (ACE-Step)) | [download](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/text_encoders/qwen_4b_ace15.safetensors) |
| `t5gemma_b_b_ul2.safetensors` | `models/text_encoders` | Stable Audio 3 | [download](https://huggingface.co/Comfy-Org/stable-audio-3/resolve/main/text_encoders/t5gemma_b_b_ul2.safetensors) |
| `4x-UltraSharp.safetensors` | `models/upscale_models` | Video Upscale (only with 4x-UltraSharp.safetensors) | [download](https://huggingface.co/Kim2091/UltraSharp/resolve/main/4x-UltraSharp.safetensors) |
| `RealESRGAN_x4plus.safetensors` | `models/upscale_models` | Creative Upscale; Video Upscale | [download](https://huggingface.co/Comfy-Org/Real-ESRGAN_repackaged/resolve/main/RealESRGAN_x4plus.safetensors) |
| `RealESRGAN_x4plus_anime_6B.safetensors` | `models/upscale_models` | Video Upscale (only with RealESRGAN_x4plus_anime_6B.safetensors) | [OpenModelDB (upscalers)](https://openmodeldb.info/) |
| `ace_1.5_vae.safetensors` | `models/vae` | Music (only with Quick (ACE-Step)) | [download](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/vae/ace_1.5_vae.safetensors) |
| `ae.safetensors` | `models/vae` | Composition & Style; Creative Upscale; Z-Image Turbo | [download](https://huggingface.co/Comfy-Org/HiDream-I1_ComfyUI/resolve/main/split_files/vae/ae.safetensors?download=true) |
| `ema_vae_fp16.safetensors` | `models/vae` | SeedVR2 Upscale; Video Upscale (only with AI detail (SeedVR2)) | [search Hugging Face](https://huggingface.co/models?search=ema_vae_fp16) |
| `marigold_v2_albedo_vae.safetensors` | `models/vae` | Image Maps (only with Albedo (true color)); Materials | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/vae/marigold_v2_albedo_vae.safetensors) |
| `marigold_v2_depth_log_stage2_vae.safetensors` | `models/vae` | Image Maps; Materials | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/vae/marigold_v2_depth_log_stage2_vae.safetensors) |
| `marigold_v2_normals_vae.safetensors` | `models/vae` | Image Maps (only with Surface normals); Materials | [download](https://huggingface.co/Comfy-Org/marigold-v2-0/resolve/main/vae/marigold_v2_normals_vae.safetensors) |
| `minimax_h3_audio_vae_fp32.safetensors` | `models/vae` | MiniMax H3 | [download](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) |
| `minimax_h3_video_vae_int8_convrot.safetensors` | `models/vae` | MiniMax H3 | [download](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors) |
| `qwen_image_2.1_vae_bf16.safetensors` | `models/vae` | Qwen Image 2.1 | [download](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors) |
| `qwen_image_vae.safetensors` | `models/vae` | Krea 2 Turbo | [download](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/vae/qwen_image_vae.safetensors) |
| `trellis_2_shape_vae_bf16.safetensors` | `models/vae` | 3D Model | [download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/vae/trellis_2_shape_vae_bf16.safetensors) |
| `trellis_2_texture_vae_bf16.safetensors` | `models/vae` | 3D Model | [download](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/vae/trellis_2_texture_vae_bf16.safetensors) |
| `sheetsage2_bf16.safetensors` | `models/audio_encoders` | Music (only with Cover a song) | [download](https://huggingface.co/Comfy-Org/YuE2/resolve/main/audio_encoders/sheetsage2_bf16.safetensors) |
| `birefnet_v2_dis5k_bf16.safetensors` | `models/background_removal` | Background Remover (only with Fine detail) | [download](https://huggingface.co/Comfy-Org/BiRefNet-v2/resolve/main/background_removal/birefnet_v2_dis5k_bf16.safetensors) |
| `birefnet_v2_hrsod_bf16.safetensors` | `models/background_removal` | Background Remover (only with Large picture) | [download](https://huggingface.co/Comfy-Org/BiRefNet-v2/resolve/main/background_removal/birefnet_v2_hrsod_bf16.safetensors) |
| `birefnet_v2_cod_bf16.safetensors` | `models/background_removal` | Background Remover (only with Hard to see) | [download](https://huggingface.co/Comfy-Org/BiRefNet-v2/resolve/main/background_removal/birefnet_v2_cod_bf16.safetensors) |
| `birefnet_v2_lite_dis5k_bf16.safetensors` | `models/background_removal` | Background Remover (only with Quick) | [download](https://huggingface.co/Comfy-Org/BiRefNet-v2/resolve/main/background_removal/birefnet_v2_lite_dis5k_bf16.safetensors) |
| `ace_music_v1_flash_int8_convrot.safetensors` | `models/checkpoints` | Music (only with Long song or Cover a song) | [download](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors) |
| `relayvsr_x2_lightx2v_int8_convrot.safetensors` | `models/diffusion_models` | Video Upscale (only with Restore 2×) | [download](https://huggingface.co/Comfy-Org/RelayVSR/resolve/main/diffusion_models/relayvsr_x2_lightx2v_int8_convrot.safetensors) |
| `relayvsr_x4_int8_convrot.safetensors` | `models/diffusion_models` | Video Upscale (only with Restore 4×) | [download](https://huggingface.co/Comfy-Org/RelayVSR/resolve/main/diffusion_models/relayvsr_x4_int8_convrot.safetensors) |
| `Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors` | `models/diffusion_models` | Kandinsky Upscale | [download](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot/resolve/main/Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors) |
| `comfy_tatami_basecolor.safetensors` | `models/loras` | Materials | [download](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_basecolor.safetensors) |
| `comfy_tatami_normal.safetensors` | `models/loras` | Materials | [download](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_normal.safetensors) |
| `comfy_tatami_height.safetensors` | `models/loras` | Materials | [download](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_height.safetensors) |
| `comfy_tatami_roughness.safetensors` | `models/loras` | Materials | [download](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_roughness.safetensors) |
| `comfy_tatami_ao.safetensors` | `models/loras` | Materials | [download](https://huggingface.co/Comfy-Org/Comfy-Tatami/resolve/main/loras/comfy_tatami_ao.safetensors) |
| `h3_character_swap_v1.5.safetensors` | `models/loras` | MiniMax H3 (only with Swap a character) | [download](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA/resolve/main/h3_character_swap_v1.5.safetensors) |
| `relayvsr_flash_vae_x2_fp32.safetensors` | `models/vae` | Video Upscale (only with Restore 2×) | [download](https://huggingface.co/Comfy-Org/RelayVSR/resolve/main/vae/relayvsr_flash_vae_x2_fp32.safetensors) |
| `relayvsr_flash_vae_x4_fp32.safetensors` | `models/vae` | Video Upscale (only with Restore 4×) | [download](https://huggingface.co/Comfy-Org/RelayVSR/resolve/main/vae/relayvsr_flash_vae_x4_fp32.safetensors) |

### Tools that are off by default

| File | Put it in | Needed for | Get it |
| --- | --- | --- | --- |
| `dino_v3_vit_h.safetensors` | `models/clip_vision` | Gaussian Splats (only with Tripo Splat) | [download](https://huggingface.co/VAST-AI/TripoSplat/resolve/main/clip_vision/dino_v3_vit_h.safetensors) |
| `sensenova_u1.6_8b_mot_int8_convrot.safetensors` | `models/checkpoints` | SenseNova U1.6 | [download](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/checkpoints/sensenova_u1.6_8b_mot_int8_convrot.safetensors) |
| `anima-base-v1.0.safetensors` | `models/diffusion_models` | Anima | [download](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/diffusion_models/anima-base-v1.0.safetensors) |
| `anima-preview2.safetensors` | `models/diffusion_models` | Anima (only with anima-preview2.safetensors) | [search Hugging Face](https://huggingface.co/models?search=anima-preview2) |
| `mage_flow_edit_turbo_int8_convrot.safetensors` | `models/diffusion_models` | Mage Flow Edit | [download](https://huggingface.co/Comfy-Org/Mage-Flow/resolve/main/diffusion_models/mage_flow_edit_turbo_int8_convrot.safetensors) |
| `mage_flow_turbo_int8_convrot.safetensors` | `models/diffusion_models` | Mage Flow Turbo | [download](https://huggingface.co/Comfy-Org/Mage-Flow/resolve/main/diffusion_models/mage_flow_turbo_int8_convrot.safetensors) |
| `triposplat_fp16.safetensors` | `models/diffusion_models` | Gaussian Splats (only with Tripo Splat) | [download](https://huggingface.co/VAST-AI/TripoSplat/resolve/main/diffusion_models/triposplat_fp16.safetensors) |
| `GFPGANv1.4.pth` | `models/facerestore_models` | Face Swap | see the ReActor install notes |
| `film_net_fp16.safetensors` | `models/frame_interpolation` | Frame Interpolation | [download](https://huggingface.co/Comfy-Org/frame_interpolation/resolve/main/frame_interpolation/film_net_fp16.safetensors) |
| `inswapper_128.onnx` | `models/insightface` | Face Swap | see the ReActor install notes |
| `krea2_style_reference.safetensors` | `models/loras` | Krea 2 Style Reference | [download](https://huggingface.co/Comfy-Org/Krea-2/resolve/main/loras/krea2_style_reference.safetensors) |
| `sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors` | `models/loras` | SenseNova U1.6 (only with Turbo) | [download](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/loras/sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors) |
| `gemma4_e4b_it_fp8_scaled.safetensors` | `models/text_encoders` | Gemma 4 Vision | [download](https://huggingface.co/Comfy-Org/gemma-4/resolve/main/text_encoders/gemma4_e4b_it_fp8_scaled.safetensors) |
| `qwen3vl_4b_bf16.safetensors` | `models/text_encoders` | Mage Flow Edit; Mage Flow Turbo | [download](https://huggingface.co/Comfy-Org/Mage-Flow/resolve/main/text_encoders/qwen3vl_4b_bf16.safetensors) |
| `qwen_3_06b_base.safetensors` | `models/text_encoders` | Anima | [download](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/text_encoders/qwen_3_06b_base.safetensors) |
| `4x-UltraSharp.pth` | `models/upscale_models` | Sharpen Upscale (only with 4x-UltraSharp.pth) | [OpenModelDB (upscalers)](https://openmodeldb.info/) |
| `4x_NMKD-Siax_200k.pth` | `models/upscale_models` | Sharpen Upscale (only with 4x_NMKD-Siax_200k.pth) | [OpenModelDB (upscalers)](https://openmodeldb.info/) |
| `flux2-vae.safetensors` | `models/vae` | Gaussian Splats (only with Tripo Splat) | [download](https://huggingface.co/Comfy-Org/Lens/resolve/main/vae/flux2-vae.safetensors) |
| `mage_flow_vae_bf16.safetensors` | `models/vae` | Mage Flow Edit; Mage Flow Turbo | [download](https://huggingface.co/Comfy-Org/Mage-Flow/resolve/main/vae/mage_flow_vae_bf16.safetensors) |
| `triposplat_vae_decoder_fp16.safetensors` | `models/vae` | Gaussian Splats (only with Tripo Splat) | [download](https://huggingface.co/VAST-AI/TripoSplat/resolve/main/vae/triposplat_vae_decoder_fp16.safetensors) |

**LoRAs** go in `models/loras`. The LoRA Stack on each tool lists what you have, and the hub reads trigger words from the files where it can. A speed LoRA made for a tool's model (for example `…lightning…8steps`) is used automatically for Live drafts. The camera dial on Qwen Image 2.1 needs the [Multiple-Angles LoRA](https://huggingface.co/akhaliq/Qwen-Image-2.1-Multiple-Angles-LoRA).

### Roto (LTX-2.5 Alpha Gen)

LTX-2.5 is free for companies under $10M a year in revenue; above that it needs a licence from Lightricks. The Alpha Gen LoRA is gated: accept its terms on Hugging Face before downloading.

| File | Put it in | Get it |
| --- | --- | --- |
| `ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors` | `models/diffusion_models` | [download](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors) |
| `ltx-2.5-22b-ic-lora-alpha-gen-0.9.safetensors` | `models/loras` (any subfolder) | [download](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Alpha-Gen/resolve/main/ltx-2.5-22b-ic-lora-alpha-gen-0.9.safetensors) |
| `ltx-2.5-video-vae-bf16.safetensors` | `models/vae` | [download](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/vae/ltx-2.5-video-vae-bf16.safetensors) |
| `ltx-2.5-audio-vae-bf16.safetensors` | `models/vae` | [download](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/vae/ltx-2.5-audio-vae-bf16.safetensors) |
| `gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors` | `models/text_encoders` | [download](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors) |
| `ideogram_4.6_int8_convrot.safetensors` | `models/diffusion_models` | Ideogram 4.6 | [sign in and download](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/diffusion_models/ideogram_4.6_int8_convrot.safetensors) |
| `qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors` | `models/loras` | Ideogram 4.6 | [sign in and download](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/loras/qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors) |

### OMNI, SHOWRUNNER and MICRODRAMA

These use files already listed above: Z-Image Turbo (int8), `qwen_3_4b`, `ae`, MoGe, BiRefNet and Stable Audio 3 with `t5gemma_b_b_ul2`. The LLM script writer uses `qwen3vl_4b_fp8_scaled`; OMNI's hi-res pass uses `RealESRGAN_x4plus` and its Smooth ×2 uses `film_net_fp16`. Every one has a Download button in the hub.

## 6. LM Studio (optional)

The Agent, Night Shift, prompt Enhance, Variations and Breed use a local LLM through LM Studio.

1. Install [LM Studio](https://lmstudio.ai).
2. Open the hub's **Agent** page. The LM Studio panel there can download and load the recommended model (Qwen3.5 4B) in one click.
3. In LM Studio, go to **Developer › Server Settings** and turn on **Enable CORS**. Then start the server (default port 1234). Tick "Run the LLM server on login" if you want it always on.
4. Any OpenAI-compatible server works too: set the address, model name and key under **Connection settings** on the Agent page.

Tips:
- A model that can see images (Qwen3.5 can) lets Night Shift review its own takes. Without one, it steers from the prompts and your picks.
- **Step aside for heavy renders** (on by default) unloads the LLM before big jobs so ComfyUI gets the whole card, then reloads it.
- If you use a "thinking" model and see "the model did not answer in JSON", switch off thinking for that model in LM Studio or pick a non-thinking model.

## 7. Troubleshooting

- **The status stays red.** Check that ComfyUI is running, the address matches, and you started it with `--enable-cors-header`.
- **"Model not found".** Press **Check my install** on that tool, then **Download**. It names the file and the folder it goes in.
- **Download says it couldn't reach the file.** The file may need a Hugging Face sign-in or licence click. Use **browser ↓**, then move the file into the folder shown.
- **Install says ComfyUI Manager's security setting blocks it.** The pack isn't in the Manager's list. Use **Copy link** and Manager › Install via Git URL, or set `security_level = normal-` in the Manager's `config.ini`.
- **Downloads went to the wrong place.** Settings › Downloads › Models folder › **change**, and pick ComfyUI's `models` folder.
- **Out of memory.** Turn on **Low VRAM** mode in Settings, lower the size or steps, or use the int8 variant. When a render runs out of memory, the hub offers to free VRAM and retry.
- **A tool needs a newer ComfyUI.** The front page lists which tools need which version. Update, then press **Re-check install**.
- **RTX nodes won't load.** The Nvidia VFX pack needs a CUDA 13 build of PyTorch in the same Python that runs ComfyUI.
- **HDR video looks flat.** HDR files are BT.2020 HLG or PQ. Players without HDR show them washed out; grade them on an HDR timeline.
