# Technical details

How version 0.1.0 runs Ming-Image inside Forge Neo. For everyday use, see [Getting Started](https://github.com/eduardoabreu81/ming-image-forge-neo/wiki/Getting-Started).

## Overview

Forge Neo itself loads the checkpoint, the text encoder and the autoencoder with its own loader, samples with its own samplers and manages memory as it does for any model. The extension teaches Forge what Ming-Image is, at runtime. It installs no Python packages and **changes no Forge Neo file**: everything is added by hooks when the extension starts, after a compatibility check, and anything that is not Ming-Image goes through Forge's original code untouched.

The text encoder and the Ming-Image paths of the image model are ported from ComfyUI's Ming-Image support (commit `5f0d863`), with the sampling of Ming-Image's reference implementation (inclusionAI/Ming-Image, commit `d561511`). The image model builds on Forge Neo's own NextDiT, and the vision tower is Forge Neo's own Qwen2.5-VL one.

## The model

- **Image model (DiT).** Z-Image's NextDiT: width 3840, 30 heads, 30 layers plus 2 noise-refiner and 2 context-refiner layers, patch 2, 16 latent channels, 3D RoPE (axes 32, 48, 48, theta 256). Ming-Image's differences: the caption is the text encoder's 256 query tokens through the caption embedder, followed by a "direct" context already 3840 wide; latents carry a frame axis (B, 16, F, H, W); the output is negated and the timestep is `1 − sigma`. Design pads the caption length to a multiple of 32 only where the image positions start (no padding tokens); Design-Layer pads the caption and the image tokens to multiples of 32 with learned tokens.
- **Text encoder.** Ling-mini-2.0 (BailingMoeV2): 20 layers, hidden size 2048, 16 query and 4 key-value heads, partial "video" RoPE; layer 0 dense, layers 1-19 mixture-of-experts with 256 experts, top-8 chosen in groups (8 groups, best 4), a shared expert, and a separate gate for image tokens. The prompt goes in Ming-Image's chat template, whose answer is one image block; that block becomes 256 learned query tokens. Their final states go through a **connector** (a Qwen2-1.5B-sized transformer, 28 layers) to become the caption features (2560 wide). The states of the prompt tokens before the block, taken at the inputs of layers 5 and 12 and at the output, become the direct context.
- **Vision tower** (editing and Design-Layer). Qwen2.5-VL style, 32 blocks, reading each picture at a fixed 451,584 pixels in 14-pixel patches merged 2×2, then Ming-Image's projection into the language model.
- **Autoencoder.** The Qwen-Image / Wan 2.1 architecture with four channels in and out (RGBA), 16 latent channels, latents scaled by 8.0064 with no mean or standard deviation. It loads through Forge's own Qwen-Image branch.
- **Tokenizer.** Shipped with the extension (from inclusionAI/Ming-Image-0.2-Design); the copy inside the text encoder file is not used.

## Loading

- **Recognition.** A Ming-Image DiT is a NextDiT of width 3840 without Z-Image's padding tokens. Design-Layer has the padding tokens, like Z-Image, so the `ming_image` metadata in Comfy-Org's files (or ComfyUI's `__ming_image__` marker) tells them apart; the extension watches Forge's file reads to give the detection that metadata.
- **Names.** The int8 checkpoints use ComfyUI's tensor names, which Forge's NextDiT shares; the bf16 checkpoints use diffusers' names, which are converted on load (q, k and v concatenated).
- **Text encoder.** Routed through Forge's Qwen3 loader branch with Ming-Image's module in place of Forge's class, stored in bfloat16 where the GPU has it (Forge's text-encoder default is float16). The language-model head is left out.
- **Experts.** The 256 experts per layer are stored as banks with a leading expert dimension, which no Forge layer holds. The extension keeps them as they are in the file - bfloat16, INT8 with per-row scales and ConvRot rotation, or W4A8 (4-bit codes on the INT8 grid with a codebook) - and builds one expert's weight at a time, rotating the input once per layer. CPU tests check the W4A8 decoding bit for bit against comfy-kitchen's.

## Sampling

- **Schedule.** Upstream's flow grid `shift(linspace(1, 0, n))`. Upstream appends a last step from 0 to 0 that changes nothing; Forge's samplers stop at the first 0, giving the same picture in `n − 1` model calls.
- **Shift.** `e^mu`, with `mu = 1.35` from 1024×1024 up and a line from 0.5 (256 image tokens) to 1.15 (4096) below it - upstream's dynamic shift. The preset's Shift slider overrides it when shown.
- **CFG.** Upstream skips CFG at guidance 1 and otherwise computes `pos + g · (pos − neg)`, so Forge's CFG is upstream's plus one. The negative is the positive conditioning zeroed, of the same length; the extension hands the engine the positive prompts before Forge encodes the negative one.

## Inside a generation

1. **Before processing** (`process`): the engine forgets the last generation's references; for Design-Layer the img2img requirement, Denoising strength 1 and the default prompt are applied; with **Transparent background** the phrase goes in front of the prompts.
2. **Conditioning:** a layout cut by Forge's comments or sd-dynamic-prompts is replaced by the prompt as written; braces lost to sd-dynamic-prompts are put back; the prompt goes through the chat template with one image block per reference, then the text encoder. Conditionings are cached by prompt and reference hashes.
3. **Before sampling:** each reference is resized to the output size, encoded by the autoencoder and given to the DiT as a clean frame after the target frames, with the same timestep embedding; their outputs are dropped. For Design-Layer, the img2img latent and the noise get N + 1 frames.
4. **Decoding:** each frame is decoded on its own (the autoencoder would read a frame axis as time). The alpha is composited on white, or kept for the saved PNG with **Transparent background**. For Design-Layer, Forge gets the composite and the layers wait for the script.
5. **After processing:** the alpha is attached to each saved picture (cleaned as in the Qwen-Image 2.1 extension); Design-Layer's layers are saved as `-layerNN.png` and added to the gallery.

## Layout recovery

Forge Neo removes `#` and `//` comments from prompts, and sd-dynamic-prompts strips braces and cuts at `#`. When the prompt the model would get equals the prompt as written less its comments and braces, the written one is used. Separately, a layout whose braces were stripped is rebuilt from its shape: braces around the whole, around the value of `canvas_settings` (it ends where the next top-level key starts) and around each element of a list of key-value pairs (a new element starts when a key repeats). Only braces are inserted, and the result is used only if it parses as a Ming-Image layout. Words after the layout (a LoRA trigger) are kept one space after it.

## Parity with ComfyUI

Measured on the A40 with the real weights, the bf16 checkpoint and the same prompt (the CALM poster, 1024×1024): the extension's tensors against ComfyUI `5f0d863`'s, as relative L2 differences in bf16.

| Measure | int8 text encoder | W4A8 text encoder |
| --- | --- | --- |
| Token ids | 48 = 48 | 48 = 48 |
| Caption features (256 queries) | 3.8e-3 | 4.1e-3 |
| DiT velocity with ComfyUI's conditioning | 0 (identical) | 0 (identical) |
| MoE routing (top-8 sets that agree) | 93% | 94% |
| DiT velocity end to end | 7.8e-2 | 6.4e-2 |

- **The image model is identical to ComfyUI's** given the same conditioning, once its RoPE tables were computed in float32 (before that fix the difference was 5.3e-2).
- **The text encoder drifts slightly from ComfyUI's.** The two implementations agree on 99.2% of the expert choices at layer 1 and diverge gradually through the layers; the rest of the end-to-end difference follows from that. It is of the same order as the difference between ComfyUI's own int8 and W4A8 text encoders (9e-2). The edits made with this extension and with ComfyUI from the same files looked the same.
- The vision tower was not compared numerically.

## Hooks

Everything is added at startup when the compatibility check passes:

| Hook | Why |
| --- | --- |
| Forge's model detection and model list | Recognize a Ming-Image DiT and register the Ming-Image model |
| `load_torch_file` | Keep the metadata of the file being read for the detection |
| `load_huggingface_component` | Build the DiT, the text encoder and the autoencoder through Forge's own branches with Ming-Image's classes |
| `replace_state_dict` | Put the text encoder selected under VAE / Text Encoder where Ming-Image looks for it |
| `setup_conds`, `calculate_hr_conds` | Recover layouts and hand the engine the positive prompts before the negative is encoded |
| `ConditionCrossAttn.can_concat` | Keep conditionings of different lengths apart |
| `dynamic_args.can_reference` | Let ImageStitch Integrated pass its pictures to Ming-Image |
| `samples_to_images_tensor` | Live preview of Design-Layer's first frame only |
| Schedulers, presets, settings | The Ming schedule, the Ming-Image and Ming-Image Layer presets (ming and ming-layer on an older Forge Neo), the editing setting |

## Licenses

The extension is AGPL-3.0. The code ported from ComfyUI is under the GNU General Public License v3.0; the sampling, the layout schema, the four-seasons example and the tokenizer from inclusionAI's Ming-Image are under the MIT License. The weights are not part of the extension; inclusionAI releases them under the MIT License. See the repository's NOTICE.
