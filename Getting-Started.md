# Getting started

From installing the extension to your first picture, layout, edit, cutout and layers. Everything here was checked on an NVIDIA A40 (48 GB) with Forge Neo 2.33 (commit `6d5aa3bc`).

## 1. Install

1. Update Forge Neo on the `neo` branch. On an older (or much newer) Forge Neo the extension stays disabled and lists what is missing in the console.
2. **Extensions** → **Install from URL**, paste `https://github.com/eduardoabreu81/ming-image-forge-neo`, **Install**, then restart the WebUI.
3. The console should say `[Ming-Image] native backend enabled (torch ...)`.

## 2. Download the files

From [Comfy-Org/Ming-Image](https://huggingface.co/Comfy-Org/Ming-Image):

| Part | File | Size | Folder |
| --- | --- | ---: | --- |
| Checkpoint | `diffusion_models/ming_image_0.2_design_bf16.safetensors` (or `..._int8_convrot`, 6.2 GB) | 12.3 GB | `models/Stable-diffusion` |
| Text encoder | `text_encoders/ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors` (or `..._w4a8`, 12.8 GB) | 19.5 GB | `models/text_encoder` |
| Autoencoder | `vae/ming_image_vae_bf16.safetensors` | 0.25 GB | `models/VAE` |

Restart Forge Neo so the text encoder appears in the list. Which file to pick: [Models](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Models).

## 3. Your first picture

1. Pick the **Ming-Image** UI preset (**ming** on an older Forge Neo). It sets Euler, the **Ming** schedule, 12 steps and CFG 1.
2. Pick the checkpoint, then under **VAE / Text Encoder** the text encoder and `ming_image_vae_bf16`.
3. Set 2048×2048 (upstream's default) or 1024×1024.
4. Prompt: `A minimalist poster: a red circle on cream paper, the word CALM in bold sans-serif`
5. Leave the negative prompt empty and click **Generate**.

[![The CALM poster](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg)

*Seed 42, int8 checkpoint and text encoder, 2048×2048.*

## 4. A layout

Paste Ming-Image's own [four-seasons example](https://github.com/inclusionAI/Ming-Image) (`assets/t2i_four_seasons_cabin_prompt.json` in its repository, also printed in [All Generations](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/All-Generations#the-four-seasons-layout)) as the whole prompt and generate at 2048×2048. Or draw the layers with [Regional Boxes](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Regional-Boxes). How the JSON works: [Layout JSON](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON).

## 5. An edit

1. Send the picture to **img2img**.
2. Set **Denoising strength** to 1.
3. Prompt: `Change the word CALM to RELAX, keep everything else`
4. **Generate.** The infotext says `Ming references: 1`.

More in [Editing and References](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Editing-and-References).

## 6. A cutout

Open the **Ming-Image** section under the generation settings, tick **Transparent background (RGBA PNG)** and write the subject, for example `A glossy red apple, isolated`. The saved PNG has an alpha channel. More in [Transparency](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Transparency).

## 7. Layers

1. Download `ming_image_0.1_design_layer_int8_convrot` (to `models/Stable-diffusion`) and `ming_image_0.1_ling_mini_2.0_layer_int8_convrot` (to `models/text_encoder`), and restart.
2. Pick the **Ming-Image Layer** preset (**ming-layer** on an older Forge Neo), the Design-Layer checkpoint and its own text encoder.
3. In **img2img**, put the picture in and write `Decompose this image into 4 layers.`
4. **Generate.** The gallery shows the composite, then layers 1 to 4.

More in [Layers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layers).

## Before uninstalling

Switch the UI preset to another one first: the **Ming-Image** and **Ming-Image Layer** presets (**ming** and **ming-layer** on an older Forge Neo) exist only while the extension is installed.
