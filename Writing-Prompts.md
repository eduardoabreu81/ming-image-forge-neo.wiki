# Writing prompts

Ming-Image Design reads two kinds of prompt: a **plain description** and a **layout JSON**. Edits, transparency and layers each add a little on top.

## Plain prompts

- Describe the picture as you would to a designer: the kind of picture, the main shapes, the colors, the material, the light.
- Put the **exact words** of any text in the prompt. `the word CALM in bold sans-serif` gave a sharp CALM in every test.
- Expect made-up small print around the main text: every CALM poster got tiny lines such as `IF PEMBLENSTIONS` that nobody asked for.
- 2048×2048 is upstream's default size for text to image.

Example (seed 42):

```text
A minimalist poster: a red circle on cream paper, the word CALM in bold sans-serif
```

## Layout prompts

For designs with several parts - panels, a title, a product, a background - write the whole prompt as Ming-Image's JSON of `canvas_settings` and `layers`, with each layer's place and hex colors. This is what the model was trained on for structured designs, and it is the format Ming-Image's own prompt rewriter produces. See [Layout JSON](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON), or draw the layers with [Regional Boxes](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Regional-Boxes).

## Edits

Say what changes and what stays, in one sentence:

```text
Change the word CALM to RELAX, keep everything else
```

Use img2img with Denoising strength 1. One reference picture works; two did not ([Editing and References](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Editing-and-References)).

## Transparency

Tick **Transparent background (RGBA PNG)**, or start the prompt with exactly one of upstream's phrases (never two):

- `RGBA, 4-channel, transparent background` (what the checkbox writes)
- `isolated subject, alpha matte, no background`
- `cutout PNG, alpha=0 outside the object`
- `transparent canvas, not white, not checkerboard`
- `production RGBA layer for compositing`
- `带透明通道，4通道RGBA图像`
- `透明背景，alpha通道，无底图`
- `抠图素材，背景alpha=0`
- `孤立主体，透明PNG图层`
- `不要白底，不要棋盘格，只要透明通道`

Then describe the subject: `A glossy red apple, isolated`. A prompt that starts with one of these phrases turns transparency on even without the checkbox. More in [Transparency](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Transparency).

## Layers

With the Design-Layer checkpoint, the prompt only says how many layers:

```text
Decompose this image into 4 layers.
```

A line `Number of layers: 4` works too. An empty prompt asks for 5, upstream's default. See [Layers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layers).

## Forge's prompt syntax

Forge Neo keeps A1111's composable prompts, which apply to every model:

- **Do not end a prompt with `:<number>`.** A prompt (or each part between uppercase `AND`s) that ends in `:<number>` is read as `text:weight`. With the SenseNova extension, "...after 9:15" reached the model as "...after 9" with weight 15, and the picture burned. This was found with SenseNova, not tested with Ming-Image, but it is Forge's parser, so a Ming-Image prompt ending in `aspect ratio 16:9` would lose its `:9` the same way. Add words after the number: `...after 9:15 in the morning`.
- **Write `and` in lowercase.** An uppercase `AND` as a word splits the prompt into parts, which would cut a layout in two (for example a description saying `BLACK AND WHITE`).
- **Layout JSON is safe from the weight rule**: it ends in `}`, which the rule does not match. Words you add after the layout, such as a LoRA trigger, are not: don't end them with `:<number>`.

## What the prompt goes through

The prompt is placed in Ming-Image's chat template (a system line, your text as the user's turn, an image block as the answer) and sent to the text encoder as written. Forge's attention weights such as `(word:1.2)` are not read by this text encoder: they reach the model as plain characters. Leading and trailing spaces are dropped, so the spaces a removed `<lora:...>` tag leaves behind do not change the prompt.
