# Overview

Every option tested so far, rated from 1 to 5 for **quality** and for **speed**, as a quick map. The ratings come from looking at the pictures and from the measured times on an NVIDIA A40 (48 GB); the linked pages have the numbers, the pictures and the settings.

| Rating | |
| --- | --- |
| 🟦🟦🟦🟦🟦 | 5 - the best tested |
| 🟩🟩🟩🟩 | 4 - good |
| 🟨🟨🟨 | 3 - acceptable |
| 🟧🟧 | 2 - weak |
| 🟥 | 1 - do not use |

Speed is relative within each table. Ratings are from one or two pictures per option, not benchmarks.

## Checkpoints

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| **Ming-Image 0.2 Design bf16** (Comfy-Org) - recommended | 🟦🟦🟦🟦🟦 | 🟩🟩🟩🟩 | Matches upstream's four-seasons picture; 45 s at 2048×2048 |
| Ming-Image 0.2 Design int8 ConvRot (Comfy-Org) | 🟨🟨🟨 | 🟦🟦🟦🟦🟦 | Half the size, 36 s at 2048×2048; plain prompts and edits as good as bf16, but layout labels came out twice |
| Ming-Image 0.1 Design-Layer int8 ConvRot (Comfy-Org) | 🟩🟩🟩🟩 | 🟧🟧 | Clean background layer; two layers repeated the text; 211 s for 4 layers |

Details: [Models](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Models), [Format Comparisons](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Format-Comparisons)

## Text encoders

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| **Ling-mini-2.0 int8 ConvRot** (Comfy-Org) - recommended | 🟦🟦🟦🟦🟦 | 🟩🟩🟩🟩 | The reference, 19.5 GB |
| Ling-mini-2.0 W4A8 (Comfy-Org) | 🟨🟨🟨 | 🟦🟦🟦🟦🟦 | 12.8 GB, up to 6.2 GiB less VRAM; the CALM letters came out with broken shadows |

Speed here means VRAM and file size: the generation times were the same (36.0 s against 36.3 s).

Details: [Models](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Models#text-encoders)

## Prompts and layouts

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| Plain prompt, 2048×2048, Ming-Image preset | 🟦🟦🟦🟦🟦 | 🟩🟩🟩🟩 | The main word sharp; small print around it is made up |
| Layout JSON with the bf16 checkpoint | 🟦🟦🟦🟦🟦 | 🟩🟩🟩🟩 | Panels, places and labels as written |
| Layout JSON with the int8 checkpoint | 🟨🟨🟨 | 🟦🟦🟦🟦🟦 | Places right, labels twice, one of them wrong |
| Layout with Dynamic Prompts or `#` colors | 🟦🟦🟦🟦🟦 | 🟦🟦🟦🟦🟦 | Byte-identical with Dynamic Prompts on and off; colors honored |
| Regional Boxes, drawn layout | 🟩🟩🟩🟩 | 🟦🟦🟦🟦🟦 | Places and colors followed |
| Regional Boxes, layer order (▲ ▼) | 🟧🟧 | n/a | Written to the JSON, but the text stayed on top either way |

Details: [Layout JSON](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON), [Regional Boxes](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Regional-Boxes)

## Pictures in, pictures out

| Option | Quality | Speed | Notes |
| --- | --- | --- | --- |
| Edit with one reference | 🟦🟦🟦🟦🟦 | 🟩🟩🟩🟩 | CALM became RELAX and everything else stayed; same as ComfyUI |
| Edit with two references (ImageStitch) | 🟥 | 🟩🟩🟩🟩 | Copies the second picture; ComfyUI does the same |
| Transparent background (RGBA PNG) | 🟦🟦🟦🟦🟦 | 🟦🟦🟦🟦🟦 | 82% of the background fully transparent, clean edge; 25 s at 1024×1024 |
| Design-Layer, 4 layers | 🟩🟩🟩🟩 | 🟧🟧 | Composite plus 4 RGBA layers; 34.7 GiB at the peak |

Details: [Editing and References](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Editing-and-References), [Transparency](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Transparency), [Layers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layers)

## Not rated yet

Not tested on a GPU: cards under 48 GB, LoRAs, hires fix, CFG above 1 with the Design checkpoint, img2img with a Denoising strength below 1, the Ming-Image 0.1 Design checkpoints, the bf16 Design-Layer files and the 0.1 bf16 text encoder. See the [Roadmap](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Roadmap).

## The short version

- **48 GB card:** the bf16 checkpoint and the int8 text encoder, the **Ming-Image** preset (**ming** on an older Forge Neo); about 33 GiB at the peak at 2048×2048.
- **Less VRAM:** the int8 checkpoint and the W4A8 text encoder peaked at 22.3 GiB at 2048×2048 - untested on smaller cards.
- **Text in a layout:** the bf16 checkpoint.
- **Change one thing in a picture:** img2img, Denoising strength 1, an instruction such as "Change the word CALM to RELAX, keep everything else". One picture at a time.
- **A cutout:** tick **Transparent background (RGBA PNG)**.
- **Layers for editing elsewhere:** the Design-Layer pair, the **Ming-Image Layer** preset (**ming-layer** on an older Forge Neo), img2img, `Decompose this image into 4 layers.`
