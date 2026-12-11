# Layers

[Ming-Image 0.1 Design-Layer](https://huggingface.co/inclusionAI/Ming-Image-0.1-Design-Layer) splits a picture into layers: a composite of the whole picture, then layers 1 to N from the front to the background, each an RGBA picture you can move or recolor in an image editor. This extension runs it in img2img and saves every layer as its own PNG.

| Composite | Layer 1 (front) | Layer 2 | Layer 3 | Layer 4 (background) |
| --- | --- | --- | --- | --- |
| ![The CALM poster rebuilt](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-composite.jpg) | ![The red circle with CALM, on transparency](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-01.png) | ![The word CALM in cream, on transparency](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-02.png) | ![The word CALM in grey, on transparency](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-03.png) | ![The cream paper alone, no circle](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/layer-04-background.jpg) |

*The CALM poster split into 4 layers - Design-Layer int8 with its int8 text encoder, Ming-Image Layer preset (Euler, Ming, 12 steps, CFG 3), 1024×1024, seed 42, 211 s, 34.7 GiB at the peak. The layers are transparent where the page background shows through.*

What came out: the background (layer 4) was rebuilt clean under the circle, with no trace of it; layer 1 holds the circle with its word. Layers 2 and 3 both hold the word again, so with fewer real parts than layers the model repeats one.

## How to use it

1. Download the Design-Layer pair from [Comfy-Org/Ming-Image](https://huggingface.co/Comfy-Org/Ming-Image): `diffusion_models/ming_image_0.1_design_layer_int8_convrot` (6.2 GB) and `text_encoders/ming_image_0.1_ling_mini_2.0_layer_int8_convrot` (19.5 GB). Restart Forge Neo.
2. Pick the **Ming-Image Layer** UI preset (**ming-layer** on an older Forge Neo), the Design-Layer checkpoint, and under **VAE / Text Encoder** its own text encoder and `ming_image_vae_bf16`.
3. Go to **img2img** and put the picture in.
4. Prompt: `Decompose this image into 4 layers.` (or a line `Number of layers: 4`). An empty prompt asks for 5, upstream's default.
5. **Generate.**

## What you get

- The gallery shows the composite first, then layers 1 to N. With several pictures in a batch, all the composites come first, then each picture's layers.
- When Forge saves the pictures it makes, each layer is saved next to the composite as `...-layer01.png`, `...-layer02.png` and so on, as an RGBA PNG with the same infotext. A layer whose alpha is fully opaque (usually the background) is saved as RGB.
- The infotext has `Ming layers: 4` and `Ming references: 1` (the picture being split).

## Rules the extension applies

- **img2img only.** In txt2img it stops with `Ming-Image Design-Layer decomposes a picture: put it in img2img (Denoising strength 1); txt2img has none`.
- **Denoising strength is always 1**: the layers start from noise, as upstream does; a partial denoise would start them from the composite. The console says `[Ming-Image] Design-Layer: Denoising strength 1` when it changes it.
- **The img2img picture is always the reference**, whatever the editing setting says; ImageStitch pictures are not used.
- **One layer count per batch**: if the prompts of a batch ask for different counts, the first one is used for all, and the console says so.
- **The right text encoder**: the Design-Layer and Design text encoders have the same keys. If they are mixed up, the console warns and the layers come out wrong.
- **Live preview** shows the composite only.

## Cost

The layers are extra frames in the same sequence, so the work grows with N: 4 layers at 1024×1024 took 211 s for the whole request (it was the first picture with this pair, so loading may be part of it; not measured apart) and peaked at 34.7 GiB, the highest of all our tests. Larger pictures or more layers have not been tested.

## Not tested

- The bf16 Design-Layer files.
- More or fewer than 4 layers, other sizes, batches on a GPU.
- Pictures other than a flat poster.
