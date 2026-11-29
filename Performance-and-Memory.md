# Performance and memory

Everything here was measured on **one NVIDIA A40 (48 GB VRAM)** on 28-29 November 2026, with Forge Neo 2.33 (commit `6d5aa3bc`), PyTorch 2.14 with CUDA 13.0 and comfy-kitchen 0.2.41. These are individual measurements, not guarantees: other GPUs, drives and settings will differ.

- **Time** is the whole request through Forge's API, which runs the same processing as the Generate button: text encoding, sampling, decoding and saving, and loading when the model files changed.
- **Peak VRAM** is the highest memory use of the whole GPU, sampled every 0.2 s with `nvidia-smi` during the request. It includes whatever Forge kept on the GPU at that moment.

## Generation times

ming preset (Euler, Ming, 12 steps, CFG 1), seed 42.

| Picture | Checkpoint | Text encoder | Size | Time | Peak VRAM |
| --- | --- | --- | --- | ---: | ---: |
| CALM poster (likely first after loading) | int8 | int8 | 2048×2048 | 103.6 s | 28.0 GiB |
| CALM poster (likely first after loading) | int8 | W4A8 | 2048×2048 | 90.7 s | 25.1 GiB |
| CALM poster (likely first after loading) | bf16 | int8 | 2048×2048 | 159.7 s | 31.9 GiB |
| Four-seasons layout | int8 | int8 | 2048×2048 | 36.0 s | 28.5 GiB |
| Four-seasons layout | int8 | W4A8 | 2048×2048 | 36.3 s | 22.3 GiB |
| Four-seasons layout | bf16 | int8 | 2048×2048 | 44.9 s | 33.3 GiB |
| Edit, one reference | int8 | int8 | 1024×1024 | 87.9 s | 26.8 GiB |
| Edit, one reference | bf16 | int8 | 1024×1024 | 97.8 s | 32.6 GiB |
| Edit, two references | int8 | int8 | 1024×1024 | 26.2 s | 27.7 GiB |
| Transparent apple | int8 | int8 | 1024×1024 | 25.3 s | 26.0 GiB |
| Design-Layer, 4 layers (ming-layer preset, CFG 3) | Layer int8 | Layer int8 | 1024×1024 | 210.6 s | 34.7 GiB |

Each CALM poster was most likely the first picture with its set of files, which would explain why it took much longer than the four-seasons picture with the same files. The single-reference edits also took far longer than the two-reference one; we did not measure where that time went.

## What the numbers say

- **Once loaded, a 2048×2048 picture takes about 36 s with the int8 checkpoint and 45 s with bf16**: int8 is 20% faster.
- **The W4A8 text encoder did not change the speed** (36.3 s against 36.0 s) but lowered the peak: by 6.2 GiB in the four-seasons test and 2.9 GiB in the CALM test.
- **The bf16 checkpoint** adds about 4-5 GiB over int8, in line with the file sizes (12.3 GB against 6.2 GB).
- **Design-Layer** is the heaviest: the layers are extra frames in the same sequence, so time and memory should grow with their number (only 4 layers were tested).

## Memory on smaller cards

Not tested. The lowest peak at 2048×2048 was 22.3 GiB (int8 checkpoint, W4A8 text encoder). Forge Neo can move models between the GPU and system RAM on smaller cards, but how Ming-Image behaves there, and how much system RAM it needs, has not been measured. Reports are welcome in the [issues](https://github.com/eduardoabreu81/ming-image-forge-neo/issues).

## Files on disk

| File | Size |
| --- | ---: |
| `ming_image_0.2_design_bf16` | 12.3 GB |
| `ming_image_0.2_design_int8_convrot` | 6.2 GB |
| `ming_image_0.2_ling_mini_2.0_int8_convrot` | 19.5 GB |
| `ming_image_0.2_ling_mini_2.0_w4a8` | 12.8 GB |
| `ming_image_0.1_design_layer_int8_convrot` | 6.2 GB |
| `ming_image_0.1_ling_mini_2.0_layer_int8_convrot` | 19.5 GB |
| `ming_image_vae_bf16` | 0.25 GB |

## Inside the text encoder

The text encoder is a mixture-of-experts model with 256 experts per layer, of which 8 are used per token. The extension keeps the experts as they are stored (int8 with scales, or 4-bit codes for W4A8) and builds one expert's weights at a time when a token needs it, so the experts never sit in memory at full precision.
