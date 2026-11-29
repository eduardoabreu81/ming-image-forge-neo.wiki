# Transparency

Ming-Image's autoencoder is RGBA: it decodes four channels, the fourth one being transparency. Upstream asks for it with a fixed phrase at the start of the prompt. This extension adds the phrase for you and saves the alpha in the PNG.

[![A glossy red apple on a transparent background](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/transparent-apple.png)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/transparent-apple.png)

*"A glossy red apple, isolated" with **Transparent background (RGBA PNG)** on - int8 checkpoint and text encoder, 1024×1024, seed 42, 25 s, 26.0 GiB at the peak. 82% of the picture came out fully transparent (alpha 0), with a clean edge around the apple.*

## How to use it

1. Open the **Ming-Image** section under the generation settings (txt2img or img2img).
2. Tick **Transparent background (RGBA PNG)**.
3. Describe the subject: `A glossy red apple, isolated`.
4. **Generate.** The saved PNG has an alpha channel, and the infotext says `Transparent background: True`.

The checkbox puts `RGBA, 4-channel, transparent background, ` in front of the prompt, which the infotext shows. A prompt that already starts with one of upstream's ten transparency phrases ([Writing Prompts](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Writing-Prompts#transparency)) is left as written and turns transparency on even without the checkbox. Use exactly one phrase: upstream says never to combine them.

## What happens to the alpha

- Forge works with RGB pictures, so the extension keeps the decoded alpha aside and attaches it to each saved picture.
- It is cleaned the way the Qwen-Image 2.1 extension does it: values below 6 (out of 255) become 0, and small, nearly opaque specks in the background are removed when OpenCV is available.
- If the alpha never drops below 250, the picture is saved as RGB.
- If the picture was resized after decoding (an upscaler), the alpha no longer lines up and the picture is saved as RGB.
- **Without the checkbox**, the alpha is used to composite the picture on white.

## Notes

- Pictures going in (img2img, references) get a fully opaque alpha channel.
- The checkbox also adds the phrase to the hires-fix prompt; hires fix has not been tested.
- The layers of [Design-Layer](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layers) are RGBA on their own; they do not need the checkbox.
