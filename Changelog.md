# Changelog

See also the [releases](https://github.com/eduardoabreu81/ming-image-forge-neo/releases).

## v0.3.2 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.3.1 - Edits With Any Seed

- **Edits no longer come out burned** - editing a picture with the seed and size that made it gave harsh contrast and black and white grain, on Forge Neo and on reForge. Any seed works now. Edits with the same seed and settings as before come out different; text-to-image pictures stay the same

## v0.3.0 - Runs On reForge

- **Works on reForge** - on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Gradio 6), which runs Ming-Image itself, the extension adds what reForge lacks: editing with a picture in its **Reference images** field, the `#` colors of a layout, the **Ming** schedule type with the shift that fits the picture's size, and the **Transparent background** checkbox. Without the checkbox, pictures are saved on white instead of with whatever transparency the model happens to make
- **Generates again on the current Forge Neo** - since Forge Neo's update of December 13, every Ming-Image generation stopped with `set_shift() takes 2 positional arguments but 4 were given`. It works on the new Forge Neo and on older ones
- **A layout keeps its colors with a transparent background** - with **Transparent background** on, the `#` colors of a layout were lost and it came out in grays

## v0.2.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The presets are now called **Ming-Image** and **Ming-Image Layer**, and show in Forge's **Preset Editor** (Settings > System), where you can change them
- **Shift slider from the Preset Editor** - the Preset Editor's **Show Shift Slider** checkbox decides whether your Shift is used, as the Settings page did on an older Forge Neo; your own Ming presets count too
- **The Shift actually used, in the generation parameters** - on the new Forge Neo the parameters show the shift the model ran with, which is lower than the slider for pictures under 1024x1024

## v0.1.0 - First Release

- **Ming-Image 0.2 Design in Forge Neo**: the NextDiT image model and its Ling-mini-2.0 MoE text encoder, loaded by Forge's own loader and run by Forge's own sampler
- **Layout prompts**: write the prompt as Ming-Image's JSON of `canvas_settings` and `layers`, with hex colors per layer. The layout reaches the model whole even with Forge's prompt comments or sd-dynamic-prompts on
- **Editing with a reference picture**: put a picture in img2img, say what to change, and the rest stays
- **Transparent background**: a checkbox that saves a real RGBA PNG
- **Ming-Image 0.1 Design-Layer**: splits a picture into a composite and N RGBA layers, each saved as its own PNG
- **Ming-Image** and **Ming-Image Layer** UI presets, and a **Ming** schedule: upstream's settings, ready to generate
- **Int8 and W4A8 text encoders**: the W4A8 file used up to about 6 GB less VRAM
- **[Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) 0.6.0** draws the layers for you: one box per layer, and the JSON lands in the prompt
