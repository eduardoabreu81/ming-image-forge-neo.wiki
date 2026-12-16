# Troubleshooting

The extension explains what is wrong instead of failing silently. Its messages appear in Forge's result area and in the console, starting with `[Ming-Image]` or `Ming-Image`. Find yours below.

## At startup

| Console message | What to do |
| --- | --- |
| `[Ming-Image] native backend enabled (torch ...)` | All good. |
| `[Ming-Image] this Forge Neo is too old or too new for the extension, so it stays disabled (Forge Neo itself keeps working as usual):` followed by a list | Forge Neo lacks something the extension needs, listed below the message (a module, a loader branch, an img2img attribute). Nothing was changed. Update Forge Neo (`git pull` on the `neo` branch) and restart. The extension was tested with Forge Neo 2.33 (commit `6d5aa3bc`). |
| `[Ming-Image] failed to enable, Forge Neo is unchanged:` followed by an error | Forge Neo keeps working without Ming-Image. [Report it](https://github.com/eduardoabreu81/ming-image-forge-neo/issues) with the full console output. |
| `[Ming-Image] the Ming-Image options are not available:` | The backend may work, but the **Ming-Image** section (Transparent background, layers output) failed to load. Report it with the console output. |
| `[Ming-Image] could not add its settings` / `the Ming scheduler` / `the ming UI preset` | That one piece is missing; the rest works. Without the Ming schedule the presets use **Simple**, which gives the same shifted curve on Forge's grid. |
| `[Ming-Image] could not hook the previews` | Sampling works; only the live preview of a Design-Layer generation may fail. |

## Selecting the model

| Message or symptom | What to do |
| --- | --- |
| `Ming-Image needs its Ling-mini-2.0 text encoder: select ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors ...` | Select a Ming-Image text encoder under **VAE / Text Encoder**. A new file shows up in the list after a restart. |
| `Ming-Image needs its autoencoder: select ming_image_vae_bf16.safetensors under VAE / Text Encoder` | Select the autoencoder too. |
| `[Ming-Image] WARNING: the Design-Layer DiT is loaded with ..., a Design text encoder` | Select `ming_image_0.1_ling_mini_2.0_layer_int8_convrot` for the Design-Layer checkpoint. The layers come out wrong otherwise. |
| `[Ming-Image] WARNING: a Design DiT is loaded with ..., the Design-Layer text encoder` | Select a 0.2 text encoder (`..._int8_convrot` or `..._w4a8`) for the Design checkpoint. |
| A Design-Layer checkpoint loads as Z-Image | It lacks the `ming_image` metadata of Comfy-Org's files; use [Comfy-Org's file](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Models#checkpoints). |
| The text encoder you renamed is taken for the wrong one | Design and Design-Layer text encoders have the same keys; only `layer` in the file name tells them apart. Keep Comfy-Org's names. |

## Generating

| Message or symptom | What to do |
| --- | --- |
| An edit comes out burned: harsh contrast, black and white grain | Update the extension: before version 0.3.1 that happened to an edit with the seed and size that made its picture ([why](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Editing-and-References#any-seed-works)). |
| `Ming-Image Design-Layer decomposes a picture: put it in img2img (Denoising strength 1); txt2img has none` | Design-Layer works only in img2img, with a picture. |
| `[Ming-Image] Design-Layer: Denoising strength 1` | Information: the layers always start from noise. |
| `[Ming-Image] the prompts of one batch ask for [...] layers: making N for all of them` | Give every prompt of a batch the same layer count. |
| `[Ming-Image] layers JSON taken as written: its # colors had been cut as prompt comments` | Information: Forge's comments or sd-dynamic-prompts had cut your layout, and the extension used it as you wrote it ([Layout JSON](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON#comments-and-dynamic-prompts)). |
| `Ming-Image prompt needs N <imagePatch> ...` | Your prompt contains Ming-Image's own image tokens (`<image>`, `<imagePatch>`). Remove them; the extension adds them. |
| My layout's colors are ignored, or text from the JSON appears in the picture | The layout was cut before the model got it, and the extension could not restore it: something else changed the prompt too, such as a wildcard or a `{a|b}` variant inside the layout. Keep those out of a layout. |
| Labels in a layout appear twice | The int8 checkpoint did this in our test; use bf16 ([Bloopers](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Bloopers#the-labels-that-came-out-twice)). |
| An edit with two pictures copies one of them | A limit of the model, in ComfyUI too. Use one reference. |
| img2img redraws the picture from scratch | With **[Ming-Image] Use the img2img picture as a reference image (editing)** on, the picture is a reference, not a starting point. Turn it off for ordinary img2img. |
| The PNG is not transparent | Tick **Transparent background (RGBA PNG)**. An upscaler that resizes the picture after decoding makes the alpha no longer line up, and the picture is saved as RGB; a picture whose alpha is all opaque is saved as RGB too. |
| The shift does not follow the slider | The presets hide the Shift slider and use the automatic shift; the infotext still prints the slider's value. Show the slider to use it ([Settings and Controls](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Settings-and-Controls#shift)). |
| The picture is burned, or the end of the prompt is missing, and the prompt ends in `:<number>` (`9:15`, `16:9`) | Forge Neo keeps A1111's composable syntax: a prompt, or each part between uppercase `AND`s, that ends in `:<number>` is read as `text:weight`. Found with the SenseNova extension: "...after 9:15" reached the model as "...after 9" with weight 15 and the picture burned, while ComfyUI, which has no such syntax, was clean. It is Forge behavior, so it applies to Ming-Image too (not tested with Ming-Image). Add words after the number: "...after 9:15 in the morning". A layout JSON ends in `}` and is not affected - unless words ending in `:<number>` follow it ([Writing Prompts](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Writing-Prompts#forges-prompt-syntax)). |
| A layout breaks where a description says `AND` in capitals | The same syntax splits the prompt at every uppercase `AND` as a word, so a description such as `BLACK AND WHITE` cuts the JSON in two (read from Forge's code, not tested with Ming-Image). Write `and` in lowercase, or `&`. |
| Out of memory | Cards under 48 GB have not been tested. Try the int8 checkpoint and the W4A8 text encoder (22.3 GiB at the peak at 2048×2048 on the A40) and a smaller size, and please report the result. |

## Reporting a problem

[Open an issue](https://github.com/eduardoabreu81/ming-image-forge-neo/issues) with:

- the console output from startup to the error,
- the Forge Neo version (bottom of the page) and the GPU,
- the checkpoint, text encoder and autoencoder files,
- the infotext of the generation, if there is one.
