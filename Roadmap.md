# Roadmap and current limits

**Version 0.1.0, the first release.** This is a working extension, not complete support for every Ming-Image file or workflow. The plans below are not promises or dates.

## Works now (0.1.0)

Everything here was generated on an NVIDIA A40 (48 GB) with Forge Neo 2.33 (commit `6d5aa3bc`).

- **Text to image** with Ming-Image 0.2 Design, bf16 and int8 checkpoints, on Forge Neo's own loader, samplers and memory management
- **Int8 and W4A8 text encoders**
- **Layout JSON** prompts, kept whole with Forge's prompt comments and with sd-dynamic-prompts on
- **[Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) 0.6.0** layouts drawn with the mouse
- **Editing with one reference** picture in img2img
- **Transparent background**: RGBA PNGs
- **Ming-Image 0.1 Design-Layer** (int8): a picture split into a composite and N RGBA layers
- The **ming** and **ming-layer** UI presets, the **Ming** schedule and upstream's automatic shift
- An image model numerically identical to ComfyUI's for the same conditioning

## Known limits

- **Two or more references** do not compose: the model copies one picture. ComfyUI does the same; it is the model.
- **The int8 checkpoint doubles labels** in layouts with text; use bf16.
- **Layer order** in a layout does not decide what covers what: text stays on top.
- **The text encoder** differs slightly from ComfyUI's (MoE routing agrees on about 93% of choices); the pictures look the same in our tests.
- **Design-Layer** repeats a part when asked for more layers than the picture has.

## Not tested yet

- Cards with less than 48 GB of VRAM, and the system RAM needed
- LoRAs
- Hires fix
- CFG above 1 with the Design checkpoint, and typed negative prompts
- img2img with a Denoising strength below 1
- Sizes other than 1024×1024 and 2048×2048
- Batches on a GPU (smoke-tested on the CPU with tiny models)
- The Ming-Image 0.1 Design checkpoints and their text encoders, the bf16 Design-Layer files
- Third-party repacks
- The vision tower's numbers against ComfyUI's

## To look into

- When a generation with reference pictures stops with an error, its pictures can stay loaded for the next generation (seen once, after an error that is now fixed). After an edit that finishes normally, the next text-to-image run has no references (checked). Clearing the references after an error is still to do.
- The infotext prints the hidden Shift slider's value rather than the automatic shift that was used.

## Ideas

- Measure memory and speed on 24 GB and 16 GB cards.
- Test LoRAs and hires fix.
- Compare the vision tower with ComfyUI's.

Suggestions and reports are welcome in the [issues](https://github.com/eduardoabreu81/ming-image-forge-neo/issues).
