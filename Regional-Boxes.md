# Regional Boxes

[Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) is a separate Forge Neo extension that turns boxes drawn with the mouse into the prompt format of the loaded model. Version **0.6.0** adds a **Ming-Image** format that writes the [layout JSON](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON): one box per layer, each with its description, its relation to the others, its colors and its place.

| Drawn layout, Dynamic Prompts on | Same seed, Dynamic Prompts off |
| --- | --- |
| ![A red circle above the word CALM on cream paper](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-on.jpg) | ![The same picture, byte for byte](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-off.jpg) |

*Background, circle and text drawn as three layers in the panel, through Forge's UI on the A40; 1024×1024, seed 42, sd-dynamic-prompts installed.*

## Setting it up

1. Install [Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) 0.6.0 or newer next to this extension.
2. Load a Ming-Image checkpoint, or pick the **Ming-Image** preset (**ming** on an older Forge Neo).
3. Open **Regional Boxes** in txt2img. **Auto** picks the Ming-Image format when the preset is a Ming-Image one or the checkpoint has "ming" as a word in its name (Comfy-Org's file names do); the panel shows `→ Ming-Image: layers JSON`. You can also pick **Ming-Image (layers JSON in the prompt)** yourself.

## Drawing a layout

- Set **Width** and **Height** first. The aspect ratio in the JSON comes from them.
- Describe the whole picture in **Style** and its light in **Lighting**. They become `image_style` and `ambient_lighting`.
- Draw one box per layer, **from the background up**: the first box is the bottom layer (often the whole canvas), the last one the top. **▲ ▼** move a layer back or forward.
- For each layer, write its **description** - quote the exact words of any text - and, optionally, its **relation** to the others.
- **Colors:** a swatch per color to change it, **+** to add one, **⌖** to pick one from the screen (Chrome and Edge), or paste a palette as text.
- Under each layer, its center and size as shares of the picture (`cx`, `cy`, `w`, `h`, from 0 to 1); type a number to set it exactly.
- **Additional prompt** holds what goes after the layers, such as LoRA tags.
- **Write to prompt** writes the JSON, indented the way upstream's example is. **Read from prompt** loads one back - yours, upstream's four-seasons example (which comes back byte for byte), or one from Ming-Image's prompt rewriter. Fields the panel has no box for are kept.
- Change the size afterwards and only the aspect ratio follows: the boxes are shares of the picture.

## What we tested

| Test | Result |
| --- | --- |
| A drawn layout (background, circle, the word CALM, a color per layer), 1024×1024 | Places and colors followed |
| The same with sd-dynamic-prompts on, before this extension's fix | The JSON broke and text leaked into the corner ([Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers#the-text-that-leaked-from-the-json)) |
| After the fix, Dynamic Prompts on and off | Byte-identical pictures; `#D23A2F` and `#F4EBD9` reached the model |
| Layer order swapped with ▲ ▼ | Written to the JSON, but the text stayed on top (below) |

## Layer order

The panel writes the layers in the order you set, and Ming-Image's format says they go from the background up. In our test the model did not follow it: the word stayed readable on top of the circle whether the text or the circle was the last layer.

| Text as the top layer | Circle moved above the text (▲) |
| --- | --- |
| ![CALM in white over the red circle](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-order-text-on-top.jpg) | ![CALM still in white over the red circle](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-order-circle-on-top.jpg) |

To hide something behind another layer, say so in the descriptions and relations too; that was not tested.

## Not tested

- Wide sizes from the panel, such as 2048×1152.
- Empty `hierarchy_and_relation` or `color_specs` against filled ones.
- img2img with a drawn layout.
