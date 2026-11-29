# Examples

The best results from testing this extension, with their full settings and what we learned from them. Every picture was made **inside Forge Neo** on an NVIDIA A40 (48 GB), Forge Neo 2.33, and is shown here scaled down to 900 pixels. What went wrong is in [Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers); every test picture is in [All Generations](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/All-Generations).

- [A minimalist poster](#a-minimalist-poster)
- [Four seasons from a layout](#four-seasons-from-a-layout)
- [One word changed](#one-word-changed)
- [A cutout apple](#a-cutout-apple)
- [A poster split into layers](#a-poster-split-into-layers)
- [A layout drawn with Regional Boxes](#a-layout-drawn-with-regional-boxes)

---

## A minimalist poster

[![A red circle on cream paper with CALM in bold sans-serif](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-bf16-te-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-bf16-te-int8.jpg)

| Checkpoint | Text encoder | Size | Sampler | Steps | CFG | Seed | Time |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| 0.2 Design bf16 | int8 | 2048×2048 | Euler, Ming | 12 | 1 | 42 | 159.7 s (likely with loading) |

```text
A minimalist poster: a red circle on cream paper, the word CALM in bold sans-serif
```

**What we learned:** a one-line prompt gives a finished design, with the one word asked for sharp and exact. The model adds made-up small print of its own around it.

---

## Four seasons from a layout

[![The same log cabin in four panels: spring, summer, autumn, winter](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg)

| Checkpoint | Text encoder | Size | Sampler | Steps | CFG | Seed | Time | Peak VRAM |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 0.2 Design bf16 | int8 | 2048×2048 | Euler, Ming | 12 | 1 | 42 | 44.9 s | 33.3 GiB |

Prompt: Ming-Image's own `assets/t2i_four_seasons_cabin_prompt.json`, printed in full in [All Generations](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/All-Generations#the-four-seasons-layout).

**What we learned:** a layout holds four panels with the same cabin in the same place, each with its season's light, colors and label. It matches the picture in Ming-Image's README. Use the bf16 checkpoint for this: int8 wrote every label twice ([Format Comparisons](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Format-Comparisons#the-four-seasons-layout)).

---

## One word changed

| Before | After |
| --- | --- |
| ![The CALM poster](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg) | ![The same poster reading RELAX](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-int8.jpg) |

| Checkpoint | Text encoder | Size | Mode | Denoising | Steps | CFG | Seed | Time |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 0.2 Design int8 | int8 | 1024×1024 | img2img, 1 reference | 1 | 12 | 1 | 42 | 87.9 s |

```text
Change the word CALM to RELAX, keep everything else
```

**What we learned:** the edit touched only the word: the circle, the paper, the shadow and the small print are where they were. ComfyUI made the same picture from the same files.

---

## A cutout apple

[![A glossy red apple on a transparent background](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/transparent-apple.png)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/transparent-apple.png)

| Checkpoint | Text encoder | Size | Steps | CFG | Seed | Time | Peak VRAM |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 0.2 Design int8 | int8 | 1024×1024 | 12 | 1 | 42 | 25.3 s | 26.0 GiB |

**Transparent background (RGBA PNG)** on. Prompt as written; the checkbox added the phrase in front:

```text
A glossy red apple, isolated
```

**What we learned:** a real alpha channel straight from the model: 82% of the picture at alpha 0, no white halo around the apple. No background removal tool involved.

---

## A poster split into layers

| Layer 1 (front) | Layer 2 | Layer 3 | Layer 4 (background) |
| --- | --- | --- | --- |
| ![Circle and word](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-01.png) | ![Word](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-02.png) | ![Word again](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-03.png) | ![Empty paper](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-04-background.jpg) |

| Checkpoint | Text encoder | Size | Mode | Steps | CFG | Seed | Time | Peak VRAM |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 0.1 Design-Layer int8 | Layer int8 | 1024×1024 | img2img, CALM poster | 12 | 3 | 42 | 210.6 s | 34.7 GiB |

```text
Decompose this image into 4 layers.
```

**What we learned:** the background comes back whole where the circle stood, ready to use on its own. With fewer real parts than layers, the model repeats one: layers 2 and 3 both hold the word.

---

## A layout drawn with Regional Boxes

[![A red circle above the word CALM on cream paper](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-on.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-on.jpg)

Three layers drawn in [Regional Boxes](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Regional-Boxes) 0.6.0 - the paper, the circle and the word CALM, each with its colors (`#D23A2F` and `#F4EBD9` among them) - written to the prompt with **Write to prompt**. 1024×1024, seed 42, sd-dynamic-prompts installed and on.

**What we learned:** places and colors follow the boxes, and the same picture comes out with Dynamic Prompts on and off, byte for byte.
