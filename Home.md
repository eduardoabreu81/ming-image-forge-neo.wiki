# Ming-Image for Forge Neo

Generate with [Ming-Image](https://github.com/inclusionAI/Ming-Image) by inclusionAI inside [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo) or [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge). You use the same checkpoint selector, prompt box and **Generate** button as for any other model; Ming-Image reads your prompt with its Ling-mini-2.0 text encoder (a mixture-of-experts language model) and draws it with its NextDiT image model.

[![The four-seasons layout: one log cabin in spring, summer, autumn and winter, each panel labeled](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg)](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON)

*Ming-Image's own four-seasons layout prompt, made by this extension with the bf16 checkpoint at 2048×2048 in 45 s on an A40.*

| | | |
| --- | --- | --- |
| [![The CALM poster edited to RELAX](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-int8.jpg)](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Editing-and-References) | [![A red apple on a transparent background](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/transparent-apple.png)](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Transparency) | [![The front layer of the CALM poster: the red circle and the word, on transparency](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-01.png)](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layers) |
| Editing with a reference | Transparent background | Layers (Design-Layer) |

> [!IMPORTANT]
> **Version 0.3.0.** Checked on an NVIDIA A40 (48 GB) with Forge Neo 2.34 (commit `48805ea7`) and reForge (commit `fc0ba096`). Cards with less than 48 GB have not been tested yet; the VRAM peaks on the A40 were 22.3 to 34.7 GiB ([Performance and Memory](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Performance-and-Memory)).

## What it does

- **Text to image** with Ming-Image 0.2 Design: posters, designs and scenes with sharp text, in 12 steps with no CFG pass.
- **Layout prompts:** the whole prompt as a JSON of `canvas_settings` and `layers`, each layer with its place and hex colors - kept whole even with Forge's prompt comments or sd-dynamic-prompts on ([Layout JSON](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON)), and drawn with the mouse in [Regional Boxes](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Regional-Boxes).
- **Editing:** the img2img picture as a reference, changed by an instruction ([Editing and References](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Editing-and-References)).
- **Transparency:** real RGBA PNGs from Ming-Image's RGBA autoencoder ([Transparency](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Transparency)).
- **Layers:** Ming-Image 0.1 Design-Layer splits a picture into N RGBA layers ([Layers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layers)).
- **Native Forge:** Forge Neo's own loader, samplers, memory management and presets. No separate program, no new tab, no extra Python packages, no Forge file changed.
- **reForge:** editing, layout colors, the Ming schedule type and transparent backgrounds work there too; layers are Forge Neo only ([how](https://github.com/eduardoabreu81/ming-image-forge-neo#-reforge)).

## Where to start

| | |
| --- | --- |
| New here | [Getting Started](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Getting-Started), then [Writing Prompts](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Writing-Prompts) |
| Which files and settings | The [Overview](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Overview) rates every tested option from 1 to 5 |
| See what it can do | [Examples](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Examples), what went wrong in [Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers), and every test picture in [All Generations](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/All-Generations) |
| Something went wrong | [Troubleshooting](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Troubleshooting) |
| What changed in each version | [Changelog](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Changelog) |

## What to expect

On an A40 a 2048×2048 picture takes about 36 s with the int8 checkpoint and 45 s with the bf16 one, once the files are loaded. Edits, transparent pictures and layers were made at 1024×1024; splitting a picture into 4 layers took 211 s. The text encoder is the largest file (19.5 GB in int8), so plan for it: the W4A8 version is 12.8 GB.

[Repository and README](https://github.com/eduardoabreu81/ming-image-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/ming-image-forge-neo/issues)
