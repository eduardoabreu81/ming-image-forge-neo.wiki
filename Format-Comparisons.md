# Format comparisons

The same prompt and seed generated with different checkpoint and text encoder files, to see what each format changes. For a quick summary see the [Overview](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Overview); times and memory per format are in [Performance and Memory](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Performance-and-Memory).

In short: **bf16 and int8 checkpoints give nearly the same plain picture**, but **int8 doubled the labels of a layout**; the **W4A8 text encoder** saves VRAM and costs some lettering. All on one NVIDIA A40 (48 GB), Forge Neo 2.33, ming preset (Euler, Ming schedule, 12 steps, CFG 1, automatic shift), seed 42.

- [Checkpoints: the CALM poster](#checkpoints-the-calm-poster)
- [Text encoders](#text-encoders)
- [The four-seasons layout](#the-four-seasons-layout)
- [Editing](#editing)

## Checkpoints: the CALM poster

| bf16 checkpoint, int8 text encoder | int8 checkpoint, int8 text encoder |
| --- | --- |
| ![The CALM poster, bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-bf16-te-int8.jpg) | ![The CALM poster, int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg) |
| 2048×2048 · 159.7 s · 31.9 GiB | 2048×2048 · 103.6 s · 28.0 GiB |

Nearly the same picture: **34.5 dB PSNR** between the two. The word, the circle and the layout match; only the made-up small print differs. Each was most likely the first picture after loading its files, so these times probably include loading - compare the four-seasons times below.

```text
A minimalist poster: a red circle on cream paper, the word CALM in bold sans-serif
```

## Text encoders

| int8 text encoder (19.5 GB) | W4A8 text encoder (12.8 GB) |
| --- | --- |
| ![The CALM poster, int8 text encoder](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg) | ![The CALM poster, W4A8 text encoder: the letters cast long shadows and the M is broken](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-w4a8.jpg) |
| int8 checkpoint · 103.6 s · 28.0 GiB | int8 checkpoint · 90.7 s · 25.1 GiB |

With W4A8 the composition held, but the letters came out as cut-outs with long shadows, the M broke and the circle lost its clean edge. On the four-seasons layout (below) W4A8 gave the right label names, where the int8 text encoder put WINTER in the autumn panel - so the text encoder changes details in both directions. The two text encoders differ from each other in ComfyUI too (9e-2 relative difference in the parity test), so this is the quantization, not the extension.

## The four-seasons layout

Ming-Image's own example layout prompt (`assets/t2i_four_seasons_cabin_prompt.json`, printed in full in [All Generations](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/All-Generations#the-four-seasons-layout)), 2048×2048.

| Upstream (Ming-Image's README) | bf16 checkpoint, int8 text encoder |
| --- | --- |
| ![Upstream's four panels, each labeled once](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-upstream.jpg) | ![Our four panels, each labeled once](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg) |
| reference | 44.9 s · 33.3 GiB |

| int8 checkpoint, int8 text encoder | int8 checkpoint, W4A8 text encoder |
| --- | --- |
| ![Every label twice; the autumn panel says AUTUMN then WINTER](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-int8-te-int8.jpg) | ![Every label twice, all four names right](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-int8-te-w4a8.jpg) |
| 36.0 s · 28.5 GiB | 36.3 s · 22.3 GiB |

The layout - four equal panels, the same cabin in the same place, the season light and ground - was followed in all three. **With the bf16 checkpoint each label came out once**, like upstream's. **With the int8 checkpoint every label came out twice**, and with the int8 text encoder the autumn panel's second label read WINTER. Our bf16 image model is numerically identical to ComfyUI's given the same conditioning ([Technical Details](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Technical-Details#parity-with-comfyui)), so the doubled labels come from the int8 weights.

The upstream picture is reproduced from [Ming-Image's README](https://github.com/inclusionAI/Ming-Image) (MIT License) for comparison; it was not made with the same seed or software.

## Editing

| int8 checkpoint | bf16 checkpoint | ComfyUI (int8 checkpoint) |
| --- | --- | --- |
| ![RELAX, int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-int8.jpg) | ![RELAX, bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-bf16.jpg) | ![RELAX, ComfyUI](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-comfyui.jpg) |
| 1024×1024 · 87.9 s · 26.8 GiB | 1024×1024 · 97.8 s · 32.6 GiB | not timed |

"Change the word CALM to RELAX, keep everything else", with the int8 CALM poster as the reference. The same edit in all three.
