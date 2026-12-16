# Editing and references

Ming-Image can change a picture by an instruction and keep the rest. The picture goes in as a **reference**: the text encoder's vision tower reads it as part of the prompt, and the image model sees it as a clean frame next to the one it draws.

| Original | Edit, int8 checkpoint | Edit, bf16 checkpoint | ComfyUI, same files |
| --- | --- | --- | --- |
| ![The CALM poster](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg) | ![RELAX instead of CALM](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-int8.jpg) | ![RELAX instead of CALM](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-dit-bf16.jpg) | ![RELAX instead of CALM, made in ComfyUI](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-relax-comfyui.jpg) |

*"Change the word CALM to RELAX, keep everything else" - 1024×1024, 12 steps, CFG 1, seed 42, int8 text encoder. The word changed; the circle, the paper, the shadows and even the made-up small print stayed.*

## How to edit

1. Load a Ming-Image 0.2 Design checkpoint with the **Ming-Image** preset (**ming** on an older Forge Neo).
2. Put the picture in **img2img**.
3. Set **Denoising strength** to 1.
4. Write the change as the prompt: what changes, and that the rest stays.
5. **Generate.** The infotext says `Ming references: 1`.

The setting **Settings → Stable Diffusion → Ming-Image → [Ming-Image] Use the img2img picture as a reference image (editing)** is on by default. Turn it off for ordinary img2img, where the picture is only the starting point.

Upstream's README makes no claim about editing quality for 0.2 Design (Comfy-Org's published edit workflow is for 0.1 Design); in our test with 0.2 it worked.

## Any seed works

A picture grows from random noise, and the seed and the size decide that noise. Before version 0.3.1, an edit with the seed and size that had made its picture started from the very noise the picture had grown from: the model took the match for detail, and the edit came out burned, with harsh contrast and black and white grain.

![A chef tossing vegetables over orange flames; the edit to blue flames and a white apron before version 0.3.1, burned; and the same edit now, clean](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/edit-same-seed.jpg)

*"Make the flames bright blue and the apron white, keep everything else" - int8 checkpoint, 1024×1024, 12 steps, with the seed that made the picture: the picture, the edit before version 0.3.1, and the edit now.*

The extension now shuffles the starting noise of every edit, in an order that follows from the reference picture. The same seed, settings and picture still give the same edit; it does not match the one an older version made with that seed. Pictures made from text do not change.

## More than one reference

Extra pictures can go in through **ImageStitch Integrated**, after the img2img picture (our prompt called the img2img picture Image-1 and the ImageStitch one Image-2). **With two pictures it did not work**: the model copied Image-2 and took only small details of Image-1. ComfyUI gave the same picture with the same files, so this is a limit of the model, not of the extension. Upstream uses one reference.

| Image-1 | Image-2 | This extension | ComfyUI |
| --- | --- | --- | --- |
| ![The CALM poster](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/calm-dit-int8-te-int8.jpg) | ![The four-seasons cabin](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/seasons-dit-bf16-te-int8.jpg) | ![The four-seasons cabin with the poster's small print scattered over it, no red circle](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/multi-reference-forge.jpg) | ![The same result from ComfyUI](https://raw.githubusercontent.com/wiki/eduardoabreu81/ming-image-forge-neo/media/multi-reference-comfyui.jpg) |

*"Put the red circle of Image-1 on the four-season background of Image-2" - int8 checkpoint, 1024×1024, seed 42.*

## How the pictures are used

- **In the prompt:** each reference is an image block before your text, read by the vision tower at a fixed 451,584 pixels (672×672), about 576 tokens per picture.
- **In the image model:** each reference is resized to the output's Width×Height (bilinear), encoded by the autoencoder and placed as a clean frame after the one being drawn, with the same timestep; its output is dropped.
- **The size** is your Width×Height, not upstream's 1024 buckets.
- **CFG above 1:** the negative pass gets the same references with the prompt's conditioning zeroed, as upstream does (not tested).
- **txt2img** never uses the img2img picture; hires fix in txt2img does not turn into an edit.

## Times

The two single-reference edits took 88 s (int8) and 98 s (bf16) for the whole request; the two-reference one took 26 s. We did not measure where the extra time of the first two went - probably loading after a model switch. Peaks: 26.8 GiB (int8) and 32.6 GiB (bf16). All numbers in [Performance and Memory](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Performance-and-Memory).

## Not tested

- Edits at 2048×2048.
- The vision tower's numbers against ComfyUI's (the edits matched ComfyUI's by eye).
