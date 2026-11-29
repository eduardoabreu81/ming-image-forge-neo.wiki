# All generations

Every Ming-Image picture generated while testing version 0.1.0 on the GPU: the good ones, the variants that compare formats, and the ones that went wrong. Each was made **inside Forge Neo** (2.33, commit `6d5aa3bc`) on one NVIDIA A40 (48 GB), through Forge's API or its UI, and is shown here scaled down to 900 pixels.

The captions say the checkpoint, the text encoder (**TE**), the size, the time of the whole request and the peak VRAM of the GPU. The best pictures, with what we learned from them, are in [Examples](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Examples); what went wrong and how to avoid it is in [Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers).

Unless a scene says otherwise: the **ming** preset - Euler, Ming schedule, 12 steps, CFG 1, automatic shift - seed 42, RNG CPU, autoencoder `ming_image_vae_bf16`, empty negative prompt. Checkpoints: `ming_image_0.2_design_int8_convrot` (hash `40732a86d9`), `ming_image_0.2_design_bf16` (hash `a1c168101f`) and `ming_image_0.1_design_layer_int8_convrot` (hash `ef3f306c79`). The infotexts also print `Shift: 3.0`, the hidden slider's value; the automatic shift was used ([Settings and Controls](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Settings-and-Controls#shift)).

## Scenes

- [The CALM poster](#the-calm-poster) (3)
- [The four-seasons layout](#the-four-seasons-layout) (3, plus upstream's)
- [Edit: CALM to RELAX](#edit-calm-to-relax) (2, plus ComfyUI's)
- [Edit with two references](#edit-with-two-references) (1, plus ComfyUI's)
- [A transparent apple](#a-transparent-apple) (1)
- [The CALM poster in four layers](#the-calm-poster-in-four-layers) (1 composite, 4 layers)
- [Regional Boxes: a drawn layout](#regional-boxes-a-drawn-layout) (3)
- [Regional Boxes: layer order](#regional-boxes-layer-order) (2)

---

## The CALM poster

|   |   |   |
| --- | --- | --- |
| [![CALM poster, int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg)<br>int8 · TE int8 · 2048×2048 · 103.6 s · 28.0 GiB | [![CALM poster, W4A8 text encoder](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-w4a8.jpg)<br>int8 · TE W4A8 · 2048×2048 · 90.7 s · 25.1 GiB | [![CALM poster, bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-bf16-te-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-bf16-te-int8.jpg)<br>bf16 · TE int8 · 2048×2048 · 159.7 s · 31.9 GiB |

```text
A minimalist poster: a red circle on cream paper, the word CALM in bold sans-serif
```

int8 and bf16 nearly identical (34.5 dB PSNR); W4A8 broke the letters ([Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers#the-letters-that-lost-their-footing)). The times most likely include loading the files.

---

## The four-seasons layout

|   |   |   |   |
| --- | --- | --- | --- |
| [![Upstream's picture](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-upstream.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-upstream.jpg)<br>Upstream, from Ming-Image's README (reference) | [![int8, labels twice](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-int8-te-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-int8-te-int8.jpg)<br>int8 · TE int8 · 2048×2048 · 36.0 s · 28.5 GiB | [![int8 with W4A8, labels twice](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-int8-te-w4a8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-int8-te-w4a8.jpg)<br>int8 · TE W4A8 · 2048×2048 · 36.3 s · 22.3 GiB | [![bf16, labels once](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg)<br>bf16 · TE int8 · 2048×2048 · 44.9 s · 33.3 GiB |

The layout was followed in all three; the int8 checkpoint wrote every label twice ([Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers#the-labels-that-came-out-twice)). The upstream picture is reproduced from [Ming-Image's README](https://github.com/inclusionAI/Ming-Image) (MIT License).

<details>
<summary>Prompt: Ming-Image's <code>assets/t2i_four_seasons_cabin_prompt.json</code> (MIT License), as given</summary>

```json
{
  "canvas_settings": {
    "aspect_ratio": "1:1, 2048 × 2048 px",
    "ambient_lighting": "Four season-specific lighting conditions unified by one fixed eye-level sun direction, consistent horizon at 48% canvas height, matching atmospheric depth, and natural cinematic exposure.",
    "image_style": "High-resolution cinematic photorealistic environmental concept sheet; four equal edge-to-edge vertical panels with crisp shared boundaries and no gutters, frames, extra title, or decorative inter-panel objects. Fixed 35 mm lens, eye-level three-quarter front-right camera angle, identical perspective and cabin registration in every panel. Each panel uses restrained bold uppercase condensed sans-serif labeling at the bottom."
  },
  "layers": [
    {
      "description": "Leftmost spring panel. The same small one-story rectangular log cabin appears at a fixed local position and scale: horizontal dark-brown logs, pale stone foundation, centered vertical-plank front door, two square four-pane front windows, one matching right-side window, and a charcoal standing-seam gabled roof with identical ridge height and overhang. Fresh pale-green grass, budding branches, white and pink blossoms, rain-darkened soil, shallow puddles, wet roof highlights, fine recent-rain droplets, and soft mist fill the landscape beneath an overcast clearing sky. Render the exact label \"SPRING\" centered near the bottom in bold condensed uppercase white sans-serif with a subtle dark shadow.",
      "coordinates": "cx: 0.125, cy: 0.500, w: 0.250, h: 1",
      "hierarchy_and_relation": "Complete first panel; aligned to the shared horizon and fixed cabin registration, flush with the canvas left edge and directly abutting the second panel without a gutter.",
      "color_specs": ["#A9C7D2", "#D8E4DE", "#7FAF69", "#B7D58B", "#F2D7DE", "#F4F1E8", "#5A3B28", "#2C3032", "#7B7468", "#FFFFFF"]
    },
    {
      "description": "Second summer panel. Repeat the cabin with exactly the same architecture, camera angle, local placement, dimensions, centered plank door, front and side windows, stone foundation, roof pitch, ridge height, and overhang. Surround it with lush meadow grass, dense layered deciduous foliage, full tree canopies, small sunlit shrubs, and dry natural ground; use a bright clear sky, strong warm sunlight from the same direction, crisp leaf highlights, controlled shadows, and mild atmospheric haze. Render the exact label \"SUMMER\" centered near the bottom in bold condensed uppercase white sans-serif with a subtle dark shadow.",
      "coordinates": "cx: 0.375, cy: 0.500, w: 0.250, h: 1",
      "hierarchy_and_relation": "Complete second panel; aligned to the shared horizon and fixed cabin registration, directly abutting the first and third panels without gutters.",
      "color_specs": ["#4FA9D8", "#BDE8F2", "#26733E", "#4F9A45", "#79B84A", "#D8C66A", "#5A3B28", "#2C3032", "#7B7468", "#FFFFFF"]
    },
    {
      "description": "Third autumn panel. Repeat the cabin with exactly the same architecture, camera angle, local placement, dimensions, centered plank door, front and side windows, stone foundation, roof pitch, ridge height, and overhang. Cover the landscape with amber grass, rust-orange and golden deciduous foliage, scattered fallen leaves, and a few leaves drifting naturally in the air. Use warm late-afternoon sunlight from the same direction, long soft shadows, copper rim light on logs and roof, a pale warm sky, and subtle atmospheric depth. Render the exact label \"AUTUMN\" centered near the bottom in bold condensed uppercase white sans-serif with a subtle dark shadow.",
      "coordinates": "cx: 0.625, cy: 0.500, w: 0.250, h: 1",
      "hierarchy_and_relation": "Complete third panel; aligned to the shared horizon and fixed cabin registration, directly abutting the second and fourth panels without gutters.",
      "color_specs": ["#E6B06A", "#F0D6A2", "#D66A2C", "#A84324", "#E2A62B", "#80613B", "#5A3B28", "#2C3032", "#7B7468", "#FFFFFF"]
    },
    {
      "description": "Rightmost winter panel. Repeat the cabin with exactly the same architecture, camera angle, local placement, dimensions, centered plank door, front and side windows, stone foundation, roof pitch, ridge height, and overhang. Blanket the ground and roof with natural snow accumulation while keeping doors and windows readable; add bare deciduous branches, snow-laden low shrubs, faint footprints away from the cabin, and sparse fine snowfall. Use cool blue ambient light, a pale clouded sky, soft low-contrast shadows from the same direction, icy edge highlights, and slight winter haze. Render the exact label \"WINTER\" centered near the bottom in bold condensed uppercase white sans-serif with a subtle dark shadow.",
      "coordinates": "cx: 0.875, cy: 0.500, w: 0.250, h: 1",
      "hierarchy_and_relation": "Complete fourth panel; aligned to the shared horizon and fixed cabin registration, directly abutting the third panel without a gutter and flush with the canvas right edge.",
      "color_specs": ["#AFC8DE", "#DCE8F1", "#F4F7F8", "#C6D8E5", "#8198AA", "#6D5949", "#5A3B28", "#2C3032", "#7B7468", "#FFFFFF"]
    }
  ]
}
```

</details>

---

## Edit: CALM to RELAX

img2img with the int8 CALM poster (2048×2048) as the picture, Denoising strength 1, one reference.

|   |   |   |
| --- | --- | --- |
| [![RELAX, int8](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-int8.jpg)<br>int8 · TE int8 · 1024×1024 · 87.9 s · 26.8 GiB | [![RELAX, bf16](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-bf16.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-bf16.jpg)<br>bf16 · TE int8 · 1024×1024 · 97.8 s · 32.6 GiB | [![RELAX, ComfyUI](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-comfyui.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-comfyui.jpg)<br>ComfyUI (same int8 files, Euler, Simple, 12 steps, CFG 1, seed 42) · 1024×1024 · not timed |

```text
Change the word CALM to RELAX, keep everything else
```

Infotext: `Ming references: 1`. The same edit in all three ([Editing and References](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Editing-and-References)).

---

## Edit with two references

img2img with the int8 CALM poster (Image-1) and, through ImageStitch Integrated, the bf16 four-seasons picture (Image-2); Denoising strength 1.

|   |   |
| --- | --- |
| [![Two references, this extension](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/multi-reference-forge.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/multi-reference-forge.jpg)<br>int8 · TE int8 · 1024×1024 · 26.2 s · 27.7 GiB | [![Two references, ComfyUI](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/multi-reference-comfyui.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/multi-reference-comfyui.jpg)<br>ComfyUI (same int8 files, Euler, Simple, 12 steps, CFG 1, seed 42) · 1024×1024 · not timed |

```text
Put the red circle of Image-1 on the four-season background of Image-2
```

Infotext: `Ming references: 2`. The model copied Image-2; ComfyUI did the same ([Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers#two-pictures-one-copied)).

---

## A transparent apple

|   |
| --- |
| [![A red apple on transparency](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/transparent-apple.png)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/transparent-apple.png)<br>int8 · TE int8 · 1024×1024 · 25.3 s · 26.0 GiB |

**Transparent background (RGBA PNG)** on. The prompt as Forge recorded it (the checkbox adds the phrase):

```text
RGBA, 4-channel, transparent background, A glossy red apple, isolated
```

Infotext: `Transparent background: True`. 82% of the picture at alpha 0. The infotext of this text-to-image run also says `Ming references: 2`, although no picture was given: it ran right after a two-picture edit that stopped with an error (since fixed), and that edit's pictures stayed loaded. After an edit that finishes normally, the next text-to-image run has no references (checked); see the [Roadmap](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Roadmap#to-look-into).

---

## The CALM poster in four layers

**ming-layer** preset: Euler, Ming, 12 steps, **CFG 3**. img2img with the int8 CALM poster, Denoising strength 1. Checkpoint `ming_image_0.1_design_layer_int8_convrot`, text encoder `ming_image_0.1_ling_mini_2.0_layer_int8_convrot`.

|   |   |   |   |   |
| --- | --- | --- | --- | --- |
| [![Composite](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-composite.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-composite.jpg)<br>Composite · 1024×1024 · 210.6 s · 34.7 GiB | [![Layer 1](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-01.png)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-01.png)<br>Layer 1 (front), RGBA | [![Layer 2](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-02.png)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-02.png)<br>Layer 2, RGBA | [![Layer 3](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-03.png)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-03.png)<br>Layer 3, RGBA | [![Layer 4](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-04-background.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-04-background.jpg)<br>Layer 4 (background), opaque |

```text
Decompose this image into 4 layers.
```

Infotext: `Ming layers: 4`, `Ming references: 1`. The background came back clean; layers 2 and 3 repeat the word ([Layers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layers)).

---

## Regional Boxes: a drawn layout

A full-canvas background, a circle and the word CALM drawn as three layers in [Regional Boxes](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Regional-Boxes) 0.6.0, with colors per layer, through Forge's UI. 1024×1024, seed 42, sd-dynamic-prompts installed. The JSON the panel wrote was not saved with the pictures, and their times and memory were not recorded.

|   |   |   |
| --- | --- | --- |
| [![Before the fix](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-before-fix.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-before-fix.jpg)<br>Before the fix · Dynamic Prompts on · text leaked in the corner | [![After, on](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-on.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-on.jpg)<br>After the fix · Dynamic Prompts on | [![After, off](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-off.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-off.jpg)<br>After the fix · Dynamic Prompts off · byte-identical |

After the fix the colors `#D23A2F` and `#F4EBD9` reached the model ([Layout JSON](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON#comments-and-dynamic-prompts)).

---

## Regional Boxes: layer order

The same drawn layout, with the layer order changed with ▲ ▼. 1024×1024, seed 42.

|   |   |
| --- | --- |
| [![Text on top](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-order-text-on-top.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-order-text-on-top.jpg)<br>The text as the top layer | [![Circle on top](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-order-circle-on-top.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-order-circle-on-top.jpg)<br>The circle moved above the text (▲) |

The word stayed on top in both ([Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers#the-text-that-stayed-on-top)).
