# Settings and controls

Ming-Image uses Forge Neo's own controls. The extension adds two UI presets, one schedule, one checkbox and one setting.

## UI presets

| Preset | Sampler | Schedule type | Steps | CFG | Shift slider | For |
| --- | --- | --- | ---: | ---: | --- | --- |
| **Ming-Image** (**ming**) | Euler | Ming | 12 | 1 | hidden (automatic) | Ming-Image Design: text to image, layouts, editing, transparency |
| **Ming-Image Layer** (**ming-layer**) | Euler | Ming | 12 | 3 | hidden (automatic) | Ming-Image Design-Layer |

These are upstream's settings (`inference_profile.py`). The presets are registered the same way as Forge Neo's own, so their values can be changed in Forge's **Preset Editor** (on their page of **Settings** on an older Forge Neo) and the preset keeps yours. The names in parentheses are the ones on an older Forge Neo.

## Schedule: Ming

The **Ming** schedule is upstream's flow grid: `linspace(1, 0, steps)`, shifted. Upstream's last step goes from 0 to 0 and changes nothing, so Forge runs 11 model calls for 12 steps and gets the same picture. If the schedule cannot be registered, the presets fall back to **Simple**.

## Shift

With the Shift slider hidden (the default), the shift follows the picture size, as in upstream's pipeline: `e^1.35 ≈ 3.86` from 1024×1024 up, less below it (a line from `e^0.5` at 256×256 to `e^1.15` just under 1024×1024). Show the slider on the preset in Forge's **Preset Editor** (on the preset's page of **Settings** on an older Forge Neo) and the extension uses its value instead.

> [!NOTE]
> The infotext still prints the slider's value (`Shift: 3.0` in our tests) even while the hidden slider is ignored. Our pictures were made with the automatic shift.

## CFG and the negative prompt

- **CFG 1 means no CFG pass**, which is how upstream samples the Design checkpoint: it is distilled for it.
- Upstream's guidance `g` computes `pos + g · (pos − neg)`; Forge's CFG `s` computes `neg + s · (pos − neg)`, which is `pos + (s − 1) · (pos − neg)`. So **Forge's CFG is upstream's guidance plus one**: upstream's 2.0 for Design-Layer is Forge's 3, which the Ming-Image Layer preset sets.
- With an **empty negative prompt**, the negative pass reads the prompt's own conditioning zeroed, as upstream does. A negative prompt you type is encoded like a positive one - a Forge extra, not upstream's, and not tested.

## The Ming-Image section

Under the generation settings of txt2img and img2img, the **Ming-Image** accordion (shown only while the extension is enabled) has one control:

| Control | Default | What it does |
| --- | --- | --- |
| **Transparent background (RGBA PNG)** | off | Puts upstream's phrase `RGBA, 4-channel, transparent background` in front of the prompt and saves the decoded alpha in the PNG. See [Transparency](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Transparency). |

## Settings → Stable Diffusion → Ming-Image

| Setting | Default | What it does |
| --- | --- | --- |
| **[Ming-Image] Use the img2img picture as a reference image (editing)** | on | The img2img picture goes into the prompt and the DiT as the edit's reference, before any ImageStitch pictures. Use Denoising strength 1 for a plain edit. Off: ordinary img2img. Design-Layer always uses the img2img picture. |

Changing it clears Forge's prompt cache, so the next generation encodes the prompt again.

## Infotext

| Field | Meaning |
| --- | --- |
| `Schedule type: Ming` | The Ming schedule |
| `Module 1`, `Module 2` | The autoencoder and the text encoder |
| `Transparent background: True` | The checkbox (or a transparency phrase) was on; read back by **Send to** |
| `Ming references: N` | How many reference pictures went into the prompt (editing, layers) |
| `Ming layers: N` | Design-Layer: how many layers were made |

## Size

Any width and height. 2048×2048 is upstream's default for text to image; edits, transparency and layers were tested at 1024×1024. For references, the user's Width×Height is used as is (upstream snaps edits to its 1024 buckets).

## Other Forge features

| Feature | Status |
| --- | --- |
| img2img, Denoising strength 1, as an edit | Tested |
| img2img with a Denoising strength below 1 | Works in the code (turn the reference setting off for ordinary img2img); not tested on a GPU |
| ImageStitch Integrated | Feeds extra reference pictures; two references fail ([Editing and References](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Editing-and-References)) |
| Live preview (Approx) | Uses ComfyUI's latent color factors; for Design-Layer it shows the composite. TAESD has no Ming-Image decoder |
| Hires fix | Not tested (Transparent background adds its phrase to the hires prompt too) |
| LoRAs | Not tested |
| Batch | Smoke-tested on the CPU with tiny models only |
| Forge's prompt comments, sd-dynamic-prompts | Layout JSON kept whole: [Layout JSON](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Layout-JSON#comments-and-dynamic-prompts) |
