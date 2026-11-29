# Bloopers

Not every picture comes out right. These went wrong while we tested the extension, and each one taught us something. They are here so you can recognize the problem and avoid it. Every picture was made inside Forge Neo on an NVIDIA A40 (48 GB); every other one, good or bad, is in [All Generations](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/All-Generations).

## Contents

- [The labels that came out twice](#the-labels-that-came-out-twice)
- [Two pictures, one copied](#two-pictures-one-copied)
- [The text that stayed on top](#the-text-that-stayed-on-top)
- [The text that leaked from the JSON](#the-text-that-leaked-from-the-json)
- [The letters that lost their footing](#the-letters-that-lost-their-footing)
- [The word in three layers](#the-word-in-three-layers)
- [The small print nobody asked for](#the-small-print-nobody-asked-for)

---

## The labels that came out twice

| int8 checkpoint, int8 text encoder | bf16 checkpoint, int8 text encoder |
| --- | --- |
| ![Each panel labeled twice; autumn reads AUTUMN then WINTER](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-int8-te-int8.jpg) | ![Each panel labeled once](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg) |

**What went wrong:** in Ming-Image's four-seasons layout, the int8 checkpoint wrote every label twice, one under the other, and the autumn panel's second label read WINTER. The W4A8 text encoder with the same checkpoint also doubled them (with the right names).

**Why:** the int8 weights. The bf16 checkpoint, with the same prompt, seed and text encoder, wrote each label once, as upstream's picture does; our bf16 image model gives exactly ComfyUI's output for the same conditioning.

**How to avoid it:** use the bf16 checkpoint for layouts with text.

| Size | Steps | Seed | Time (int8 / bf16) |
| --- | ---: | ---: | ---: |
| 2048×2048 | 12 | 42 | 36.0 s / 44.9 s |

---

## Two pictures, one copied

| This extension | ComfyUI, same files |
| --- | --- |
| ![The four-seasons cabin with the poster's small print over it, no red circle](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/multi-reference-forge.jpg) | ![The same result from ComfyUI](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/multi-reference-comfyui.jpg) |

**What went wrong:** asked to "Put the red circle of Image-1 on the four-season background of Image-2", the model copied Image-2 (the cabin) and took only the small print of Image-1 (the CALM poster). No circle.

**Why:** a limit of the model. ComfyUI made the same picture with the same files and prompt, and upstream uses one reference.

**How to avoid it:** edit with one reference picture at a time.

| Checkpoint | Size | References | Seed | Time |
| --- | --- | ---: | ---: | ---: |
| 0.2 Design int8 | 1024×1024 | 2 (img2img + ImageStitch) | 42 | 26.2 s |

---

## The text that stayed on top

| Text as the top layer | Circle moved above the text |
| --- | --- |
| ![CALM over the circle](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-order-text-on-top.jpg) | ![CALM still over the circle](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-order-circle-on-top.jpg) |

**What went wrong:** in Regional Boxes we moved the circle's layer above the text's (▲). The JSON changed, but the word stayed readable on top of the circle.

**Why:** the model keeps text legible; the layer order in the JSON is not enough to hide it.

**How to avoid it:** do not count on the order alone to cover text. Saying it in the descriptions and relations was not tested.

| Size | Seed |
| --- | ---: |
| 1024×1024 | 42 |

---

## The text that leaked from the JSON

![Brighter red circle, lighter paper and a stray line of text in the bottom-left corner](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-before-fix.jpg)

**What went wrong:** a layout drawn in Regional Boxes, with sd-dynamic-prompts on, before this extension's fix: the colors were lost (a brighter red, a lighter paper) and the words `aspect_ratio: Soften studio light` were printed in the corner.

**Why:** Forge's prompt comments and sd-dynamic-prompts both cut at `#`, which took the hex colors and the rest of their lines out of the JSON; Dynamic Prompts also removed the braces. The model got a broken layout and drew part of it as text.

**Fixed:** the extension now gives the model the layout as written ([Layout JSON](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON#comments-and-dynamic-prompts)). Same drawing after the fix: [Regional Boxes](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Regional-Boxes).

---

## The letters that lost their footing

![The CALM poster with letters cast as cut-outs with long shadows and a broken M](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-w4a8.jpg)

**What went wrong:** with the W4A8 text encoder, the CALM letters came out as cut-outs casting long shadows, the M split, and the circle lost its edge.

**Why:** the 4-bit experts of the W4A8 text encoder change the conditioning a little; the two text encoders differ in ComfyUI too.

**How to avoid it:** use the int8 text encoder when VRAM allows. W4A8 saved up to 6.2 GiB and did fine on the four-seasons layout.

| Checkpoint | Size | Seed | Time |
| --- | --- | ---: | ---: |
| 0.2 Design int8 | 2048×2048 | 42 | 90.7 s |

---

## The word in three layers

| Layer 1 | Layer 2 | Layer 3 |
| --- | --- | --- |
| ![Circle and word](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-01.png) | ![Word](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-02.png) | ![Word again](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-03.png) |

**What went wrong:** asked for 4 layers of a poster with three parts (paper, circle, word), Design-Layer put the word in layer 1 with the circle and again in layers 2 and 3.

**Why:** the model makes as many layers as asked; with fewer real parts it repeats one.

**How to avoid it:** ask for as many layers as the picture has parts. Other counts were not tested.

---

## The small print nobody asked for

![The CALM poster with made-up small print in the corners](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg)

**What went wrong:** every CALM poster has tiny lines of invented text in its corners - `IF PEMBLENSTIONS`, `DEFNELS`, `SAMELED` - that the prompt never mentioned.

**Why:** the model has learned that posters have small print, and fills it in. It happens with every checkpoint and text encoder we tried.

**How to avoid it:** not tested. A [layout](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON) that lists every piece of text is the obvious thing to try; the Regional Boxes posters made from a layout after the fix had none.
