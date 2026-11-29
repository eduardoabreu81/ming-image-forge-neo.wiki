# Models

Ming-Image needs three parts: the **checkpoint** (the NextDiT image model), the **text encoder** (Ling-mini-2.0, a mixture-of-experts language model, with a vision tower for reference pictures) and the **autoencoder**. This page lists the files that were checked, where they go and what has not been tested.

The extension recognizes files by their **tensor names and shapes** (and, for Design-Layer, the metadata Comfy-Org's files carry), not by their name - with one exception: the Design and Design-Layer text encoders have identical keys, so the word `layer` in the text encoder's file name is what tells them apart. Keep Comfy-Org's names.

## Folders

| Part | Forge folder | Selected in |
| --- | --- | --- |
| Checkpoint | `models/Stable-diffusion` | the checkpoint selector |
| Text encoder | `models/text_encoder` | **VAE / Text Encoder** |
| Autoencoder | `models/VAE` | **VAE / Text Encoder** |

Select one text encoder and the autoencoder. A new text encoder file appears in the list after a restart of Forge Neo.

## Recommended set

All from [Comfy-Org/Ming-Image](https://huggingface.co/Comfy-Org/Ming-Image), which repacks inclusionAI's [Ming-Image 0.2 Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) and [0.1 Design-Layer](https://huggingface.co/inclusionAI/Ming-Image-0.1-Design-Layer):

| Part | File | Size |
| --- | --- | ---: |
| Checkpoint | [ming_image_0.2_design_bf16](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/diffusion_models/ming_image_0.2_design_bf16.safetensors) | 12.3 GB |
| Text encoder | [ming_image_0.2_ling_mini_2.0_int8_convrot](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/text_encoders/ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors) | 19.5 GB |
| Autoencoder | [ming_image_vae_bf16](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/vae/ming_image_vae_bf16.safetensors) | 0.25 GB |

On the A40 this set peaked at 31.9-33.3 GiB of VRAM at 2048×2048 ([Performance and Memory](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Performance-and-Memory)).

## Checkpoints

| File | Size | Status |
| --- | ---: | --- |
| [`ming_image_0.2_design_bf16`](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/diffusion_models/ming_image_0.2_design_bf16.safetensors) | 12.3 GB | **Recommended.** Its four-seasons layout matches upstream's picture; its output matches ComfyUI's exactly given the same conditioning ([Technical Details](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Technical-Details#parity-with-comfyui)). |
| [`ming_image_0.2_design_int8_convrot`](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/diffusion_models/ming_image_0.2_design_int8_convrot.safetensors) | 6.2 GB | **Works.** Close to bf16 on a plain prompt (34.5 dB PSNR on the CALM poster) and the same edit, 20% faster at 2048×2048. In the four-seasons layout every label came out twice, and the autumn panel's second label read WINTER ([Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers#the-labels-that-came-out-twice)). |
| [`ming_image_0.1_design_layer_int8_convrot`](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/diffusion_models/ming_image_0.1_design_layer_int8_convrot.safetensors) | 6.2 GB | **Works**, with its own text encoder: [Layers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layers). |
| `ming_image_0.1_design_layer_bf16` | 12.3 GB | Recognized from its header in the CPU tests; not generated with. |
| `ming_image_0.1_design_bf16`, `ming_image_0.1_design_int8_convrot` | 12.3 / 6.2 GB | The code handles them like 0.2; not generated with. |

The bf16 files use diffusers' tensor names and the int8 files ComfyUI's; the extension reads both. A Design-Layer checkpoint has learned padding tokens, like Z-Image; the `ming_image` metadata in Comfy-Org's files is what tells it from Z-Image, so a Design-Layer file saved without that metadata (or ComfyUI's `__ming_image__` marker) loads as Z-Image.

## Text encoders

| File | Size | Status |
| --- | ---: | --- |
| [`ming_image_0.2_ling_mini_2.0_int8_convrot`](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/text_encoders/ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors) | 19.5 GB | **Recommended** for the 0.2 Design checkpoints. |
| [`ming_image_0.2_ling_mini_2.0_w4a8`](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/text_encoders/ming_image_0.2_ling_mini_2.0_w4a8.safetensors) | 12.8 GB | **Works.** The experts are 4-bit; at 2048×2048 it peaked 6.2 GiB lower than the int8 file in the four-seasons test (2.9 GiB lower in the CALM test), at the same speed. The CALM letters came out worse ([Format Comparisons](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Format-Comparisons#text-encoders)). |
| [`ming_image_0.1_ling_mini_2.0_layer_int8_convrot`](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/text_encoders/ming_image_0.1_ling_mini_2.0_layer_int8_convrot.safetensors) | 19.5 GB | **Works**, for the Design-Layer checkpoint only. |
| `ming_image_0.1_ling_mini_2.0_layer_bf16` | 36.7 GB | Not tested. |
| `ming_image_0.1_ling_mini_2.0_bf16`, `..._int8_convrot`, `..._w4a8` | 36.7 / 19.5 / 12.8 GB | For 0.1 Design; not tested. There is no bf16 text encoder for 0.2. |

Every text encoder file includes the vision tower that reads reference pictures for [editing](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Editing-and-References) and [layers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layers).

If the Design-Layer checkpoint is loaded with a Design text encoder, or the other way round, the console warns: `[Ming-Image] WARNING: the Design-Layer DiT is loaded with ..., a Design text encoder` - the layers come out wrong otherwise.

## Autoencoder

| File | Size | Status |
| --- | ---: | --- |
| [`ming_image_vae_bf16`](https://huggingface.co/Comfy-Org/Ming-Image/blob/main/vae/ming_image_vae_bf16.safetensors) | 0.25 GB | **Works** for every checkpoint. It has the Qwen-Image / Wan 2.1 architecture with **four channels in and out (RGBA)**, which is what makes [Transparency](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Transparency) and the RGBA layers possible. |

## Not supported or not tested

- **inclusionAI's original files** (the `mllm` and `diffusion` folders of the Hugging Face repositories): not tested; use Comfy-Org's repacks.
- **Third-party FP8 and INT8 repacks**: some were looked at but none was generated with.
- **Cards with less than 48 GB**: not tested yet.
