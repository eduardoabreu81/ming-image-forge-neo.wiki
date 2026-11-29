# Layout JSON

Ming-Image 0.2 Design reads a structured prompt: one JSON object that describes the canvas and then each layer of the design, from the background up, with its place and its colors. It is the format of Ming-Image's [prompt rewriter](https://github.com/inclusionAI/Ming-Image#text-to-image-prompt-rewriting) (`assets/t2i_rewriter_system_prompt.txt` in its repository), which turns a short idea into such a layout with a language model. This extension passes the JSON to the model as it is, as upstream does, and makes sure Forge does not cut it on the way.

[![The four-seasons layout: one log cabin in four panels, spring to winter, each labeled](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg)

*Ming-Image's own four-seasons layout (`assets/t2i_four_seasons_cabin_prompt.json`), bf16 checkpoint, 2048×2048, seed 42, 45 s. The full prompt is in [All Generations](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/All-Generations#the-four-seasons-layout).*

## The schema

```json
{
  "canvas_settings": {
    "aspect_ratio": "1:1, 1024 × 1024 px",
    "ambient_lighting": "Soft diffuse daylight.",
    "image_style": "Flat vector poster."
  },
  "layers": [
    {
      "description": "Cream paper background.",
      "coordinates": "cx: 0.500, cy: 0.500, w: 1.000, h: 1.000",
      "hierarchy_and_relation": "Bottom layer; fills the canvas.",
      "color_specs": ["#F4EBD9"]
    },
    {
      "description": "A red circle.",
      "coordinates": "cx: 0.500, cy: 0.420, w: 0.500, h: 0.500",
      "hierarchy_and_relation": "Above the background, centered.",
      "color_specs": ["#D23A2F", "#A82A22"]
    },
    {
      "description": "The word \"CALM\" in bold black sans-serif.",
      "coordinates": "cx: 0.500, cy: 0.850, w: 0.400, h: 0.100",
      "hierarchy_and_relation": "Topmost; below the circle.",
      "color_specs": ["#111111"]
    }
  ]
}
```

*An example in the format, from the extension's tests.*

| Key | What goes in it |
| --- | --- |
| `canvas_settings.aspect_ratio` | The ratio and the size, as `"W:H, W × H px"` |
| `canvas_settings.ambient_lighting` | The light of the whole picture |
| `canvas_settings.image_style` | The kind of picture: photo, flat vector poster, concept sheet... |
| `layers` | One object per layer, **from the background to the topmost overlay** |
| `description` | What the layer shows. Put the exact words of any text in quotes (escaped as `\"` inside the JSON) |
| `coordinates` | The layer's center and size as shares of the picture, from 0 to 1: `"cx: 0.500, cy: 0.500, w: 1.000, h: 1.000"` is the whole canvas |
| `hierarchy_and_relation` | How the layer sits among the others: above the background, left of the title, overlapping the card |
| `color_specs` | The layer's main colors, as hex codes `"#RRGGBB"` |

Write the whole prompt as the JSON: the extension recognizes a layout only at the start of the prompt.

## Tips from the tests

- **Use the bf16 checkpoint for layouts with text.** With int8 every four-seasons label came out twice, and one was wrong ([Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers#the-labels-that-came-out-twice)).
- **Layer order does not decide what covers what.** Text stayed on top of a circle even when the circle was the last layer ([Regional Boxes](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Regional-Boxes#layer-order)).
- **Colors are followed.** The circle's `#D23A2F` and the paper's `#F4EBD9` came out as written once Forge stopped cutting them (below).

## Comments and Dynamic Prompts

Two things in Forge would break a layout before it reaches the model:

- **Forge Neo's prompt comments** (**Settings → Enable comments**, on by default) treat `#` and `//` as the start of a comment that runs to the end of the line, and `/* */` as a comment block. Every hex color in `color_specs` starts with `#`, so the colors and the rest of their line are removed. So is any URL inside a description.
- **sd-dynamic-prompts** reads every `{...}` as a variant with one option and removes the braces, and it cuts at `#` too.

The extension handles both:

1. **Comments.** Forge keeps the prompt as you wrote it. When the prompt the model would get is exactly your layout less its comments (and less its braces, with Dynamic Prompts), the extension uses the layout as written instead, and the console says `[Ming-Image] layers JSON taken as written: its # colors had been cut as prompt comments`. Anything else changed on the way - a wildcard, a variant - makes the two differ, and the prompt is left as it came.
2. **Braces.** When a layout arrives without its braces, they are put back where the shape of the prompt says they go: around the whole prompt, around `canvas_settings`, and around each layer (a new layer starts when a key repeats). Only braces are added, and the result is used only if it reads as a Ming-Image layout.
3. **Words after the layout.** Forge takes `<lora:...>` tags out before the text encoder, which can leave a trigger word and stray commas after the JSON. They are kept one space after the layout, trimmed of the commas.
4. **Transparency.** A transparency phrase in front of the layout (what the **Transparent background** checkbox adds) is kept, and the layout after it is rebuilt the same way.

Tested with Regional Boxes on the A40: before the fix, with Dynamic Prompts on, the JSON broke, the colors were lost and text leaked into the picture (`aspect_ratio: Soften studio light` in a corner). After it, the pictures with Dynamic Prompts **on** and **off** were byte-identical, with the layer colors honored.

| Before the fix, Dynamic Prompts on | After, Dynamic Prompts on | After, Dynamic Prompts off |
| --- | --- | --- |
| ![Brighter red circle, lighter paper and a line of stray text in the bottom-left corner](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-before-fix.jpg) | ![The red circle in #D23A2F above CALM on #F4EBD9 paper](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-on.jpg) | ![The same picture, byte for byte](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/rb-layout-dynamic-prompts-off.jpg) |

## Forge's prompt scheduling

Forge's prompt-editing syntax uses `[ ]` and `:`, which a layout is full of. Forge's schedule parser was checked (on the CPU, with Forge Neo's own code) to return Ming-Image layouts intact - compact, indented, with words after them, or without braces - so no escaping is needed.

## Drawing instead of typing

[Regional Boxes](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Regional-Boxes) writes this JSON from boxes drawn with the mouse, and reads one back - yours, upstream's example, or one from the prompt rewriter.
