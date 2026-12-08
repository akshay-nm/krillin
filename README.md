# Prompt to video, on your own Mac

Type a prompt, get a short silent video. Everything runs locally in ComfyUI, with no add-ons.
It makes a still image from your prompt (Z-Image Turbo), then animates it (Wan 2.2 5B Turbo).

## You need

- An Apple Silicon Mac (M1 or later), a recent macOS, ideally 32 GB of memory or more
- About 45 GB of free disk space for the models

This has not been tested on a Mac yet. Expect it to be slow: minutes per clip at best.

## Set up

1. Install [ComfyUI](https://www.comfy.org/download) and update it to the latest version.
2. Download these into ComfyUI's `models` folder. ComfyUI may offer to do it for you when you open the workflow.

| File | Size | Folder |
|---|---|---|
| [z_image_turbo_bf16](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/diffusion_models/z_image_turbo_bf16.safetensors) | 12.3 GB | `models/diffusion_models` |
| [Wan2_2-TI2V-5B-Turbo_fp16](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Wan22-Turbo/Wan2_2-TI2V-5B-Turbo_fp16.safetensors) | 10.2 GB | `models/diffusion_models` |
| [qwen_3_4b](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/text_encoders/qwen_3_4b.safetensors) | 8.0 GB | `models/text_encoders` |
| [umt5_xxl_fp16](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp16.safetensors) | 11.4 GB | `models/text_encoders` |
| [ae](https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/vae/ae.safetensors) | 0.3 GB | `models/vae` |
| [Wan2_2_VAE_bf16](https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/Wan2_2_VAE_bf16.safetensors) | 1.4 GB | `models/vae` |

Don't swap in `fp8` versions: they fail on Apple's GPU.

## Make a video

1. Drag `workflow.json` into the ComfyUI window.
2. Type your prompt in box 1. Say what is in the picture and how it moves.
3. Press Run. The video is saved in ComfyUI's `output/video` folder.

It starts at 832x480 and 2 seconds. For your very first run, set box 3 to 25 frames (1 second).

- **Longer:** box 3, e.g. 49, 73, 97 or 121 frames (a multiple of 4, plus 1).
- **Sharper:** box 2, 1280x704. This is the size the video model works best at, but it is much slower.
- **Out of memory:** close other apps, then use fewer frames or a smaller size.
