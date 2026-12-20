---
name: diffusers-js
license: Apache-2.0
description: >-
  Build browser apps with Hugging Face Diffusers.js for local WebGPU image,
  video, and music generation. Use when the user mentions diffusers.js,
  @huggingface/diffusers, DiffusionPipeline, ModularPipeline, browser diffusion,
  WebGPU image generation, Wan video, ACE-Step music, Qwen-Image editing,
  from_pretrained in JavaScript, or client-side Hugging Face diffusion without
  a server API.
metadata:
  author: lum8rjack
  category: generative
  version: preview
---

# Diffusers.js

Run 🤗 Diffusers pipelines in the browser on WebGPU — no server, no API keys for open models. Built on [`@huggingface/kernels`](https://www.npmjs.com/package/@huggingface/kernels). Loads checkpoints from the Hub in native formats (safetensors, GGUF, MLX, NF4).

**Authoritative API:** `index.d.ts` in the npm package. **Agent-oriented guide:** [AGENTS.md](https://github.com/huggingface/diffusers.js/blob/main/AGENTS.md) (ships in the package).

- Blog: https://huggingface.co/blog/diffusersjs
- Repo: https://github.com/huggingface/diffusers.js
- Demo: https://huggingface.co/spaces/webgpu-kernels/diffusers.js

---

## Setup

```bash
npm install --save-exact @huggingface/diffusers@preview
```

CDN (pin exact version — API is preview):

```html
<script type="module">
  import { DiffusionPipeline, Generator } from "https://cdn.jsdelivr.net/npm/@huggingface/diffusers@VERSION";
</script>
```

**Environment**

- Browser with WebGPU (Chrome/Edge recommended)
- Serve over **HTTPS** or **localhost**
- **SSR frameworks:** client-only dynamic import — `await import("@huggingface/diffusers")` in event handlers, not on the server
- **Optional:** `chrome://flags/#enable-unsafe-webgpu` for faster kernels (subgroup matrices)

First run downloads multi-GB weights; later runs use browser cache / IndexedDB.

---

## Agent rules (non-negotiable)

1. Use only repos in **`SUPPORTED_MODELS`** (`kind: "pipeline" | "lora" | "vae"`).
2. **`await Pipeline.checkAvailability(id)`** before full download; show `reason` if `!ok`.
3. **Load models on user action** (button click), with progress UI.
4. **One inference call at a time** per pipeline; `await` each call.
5. **`await pipe.dispose()`** when done or before swapping to another large model.
6. **Never** hard-code, log, or persist Hugging Face tokens — gated models only via runtime user input (`token` in `from_pretrained`).
7. **Respect model licenses** (several models/LoRAs are NC).
8. Keep **Python Diffusers argument names**; pass options as one object; `await` all load/run calls.

---

## Quickstart

```js
import { DiffusionPipeline, Generator } from "@huggingface/diffusers";

const model_id = "prism-ml/bonsai-image-ternary-4B-mlx-2bit";

const { ok, reason } = await DiffusionPipeline.checkAvailability(model_id);
if (!ok) throw new Error(reason);

const pipe = await DiffusionPipeline.from_pretrained(model_id);
const { images } = await pipe({
  prompt: "A lighthouse on a cliff at dusk, oil painting",
  height: 1024,
  width: 1024,
  num_inference_steps: 4,
  generator: new Generator().manual_seed(0),
});

document.querySelector("img").src = URL.createObjectURL(await images[0].toBlob());
// await images[0].save("lighthouse.png");
// await pipe.dispose();
```

`DiffusionPipeline` auto-selects the pipeline class. Import a specific class (`QwenImage21Pipeline`, `WanPipeline`, …) to shrink bundles.

---

## Model picker

| Task | Default repo | Loader | Returns | Size | License |
|------|--------------|--------|---------|------|---------|
| Text-to-image | `prism-ml/bonsai-image-ternary-4B-mlx-2bit` | `DiffusionPipeline` | `{ images }` | 3.9 GB | Apache 2.0 |
| T2I + editing | `unsloth/Qwen-Image-2.1-Turbo-GGUF` | `QwenImage21Pipeline` | `{ images }` | 9.3 GB | Qwen research |
| T2I | `unsloth/flux-3-image-klein-GGUF` | `ModularPipeline` | images array | 13.1 GB | FLUX Kommunity |
| T2I | `ideogram-ai/Ideogram-4.6-dev-nf4` | `Ideogram46Pipeline` | `{ images }` | 9.7 GB | NC, **gated** |
| T2I | `carlofkl/DreamLite-mobile` | `DreamLiteMobilePipeline` | `{ images }` | 3.6 GB | CC BY-NC 4.0 |
| Upscale | `kandinskylab/Kandinsky-ImageSR-2.0-GGUF` | `ModularPipeline` | images array | 4.4 GB | MIT |
| Text-to-video | `Wan-AI/Wan2.1-T2V-1.3B-Diffusers` | `WanPipeline` | `{ frames }` | 6.7 GB | Apache 2.0 |
| Text-to-music | `ACE-Music/acestep-v15-xl-turbo-diffusers` | `AceStepPipeline` | `{ audios }` | 10.8 GB | MIT |

**Choosing:** Bonsai = friendly default (Apache, smaller). DreamLite = fastest/smallest but NC. Qwen = only built-in edit/combine. Import `SUPPORTED_MODELS` from the package for LoRAs, variants, and `gguf_file` options.

Few-step LoRAs (check NC): Wan + `Kijai/WanVideo_comfy` (4 steps), Ideogram DMD2, Qwen DMD2.

More recipes: [recipes.md](recipes.md)

---

## Python → JavaScript

| Python | Diffusers.js |
|--------|--------------|
| `Pipe.from_pretrained(id, torch_dtype=...)` | `await Pipe.from_pretrained(id, { dtype: "bfloat16" })` |
| `pipe(prompt=p, num_frames=33).frames[0]` | `const { frames } = await pipe({ prompt: p, num_frames: 33 })` |
| `generator=torch.Generator().manual_seed(0)` | `generator: new Generator().manual_seed(0)` |
| `pipe.load_lora_weights(repo, weight_name=n)` | `await pipe.load_lora_weights(repo, { weight_name: n })` |
| `Scheduler.from_config(cfg, shift=1)` | `Scheduler.from_config(cfg, { shift: 1 })` |
| `pipe.enable_model_cpu_offload()` | `pipe.enable_model_cpu_offload()` |
| `export_to_video(frames, "out.mp4", fps=16)` | `await export_to_video(frames[0], "out.mp4", 16)` |

Keyword args → single options object. Everything async.

---

## Outputs

| Type | API |
|------|-----|
| **RawImage** | `data`, `width`, `height`, `channels` — `await toBlob()`, `toCanvas()`, `await save(name)` |
| **Video** | `frames[0]` = `RawImage[]` — `await export_to_video(frames[0], filename?, fps)` → MP4 Blob |
| **RawAudio** | interleaved `Float32Array` — `toBlob()` WAV, `await save(name)` |

Pictures for edit pipelines: pipeline outputs, or `ImageData` from canvas / `createImageBitmap(file)`.

---

## Progress and cancellation

```js
const pipe = await DiffusionPipeline.from_pretrained(model_id, {
  progress_callback: ({ component, loaded, total, fromCache }) => {
    if (loaded !== undefined && total) {
      console.log(`${component}: ${Math.round((100 * loaded) / total)}%`);
    }
  },
  signal: loadAbort.signal,
});

const { images } = await pipe({
  prompt: "...",
  progress_callback: (stage, step, total) => {
    if (stage === "denoise") console.log(`Step ${step}/${total}`);
  },
  signal: genAbort.signal,
});
```

- `signal` on a **call** cancels between denoise steps.
- `signal` on **`from_pretrained`** applies for the pipeline lifetime.

---

## Memory and speed

Inference is always **WebGPU**. Control **when weights upload** and **whether stages release GPU memory**.

| Goal | Pattern |
|------|---------|
| Repeat generation, model fits GPU | Default `device_map` (omit) |
| Defer GPU upload / skip unused components | `{ device_map: "cpu" }` — upload on first use |
| Lower peak VRAM | `{ device_map: "cpu" }` + `pipe.enable_model_cpu_offload()` before first call |

```js
pipe._exclude_from_cpu_offload = ["transformer"]; // set BEFORE enable_model_cpu_offload
pipe.enable_model_cpu_offload();
```

Modular pipelines (FLUX.3 Klein, Kandinsky): `await pipe.load_components()` or pass options in modular calls as docs specify.

---

## Features (short)

- **LoRA:** `load_lora_weights`, `set_adapters`, `unload_lora_weights`
- **Schedulers:** swap via `from_config` (e.g. `FlowMatchEulerDiscreteScheduler`)
- **Seeds:** `new Generator().manual_seed(42)` matches PyTorch CPU; `new Generator("mps")` matches Apple MPS
- **Live previews (Qwen):** `callback_on_step_end` + `decode_latents` + tiny VAE `madebyollin/taeqi2_1`
- **Wan cache:** `pipe.transformer.enable_cache(new FirstBlockCacheConfig({ threshold: 0.05 }))`

---

## Limitations (preview)

- Only **`SUPPORTED_MODELS`** checkpoints load today
- Large first-time downloads; GPU memory not exposed by browsers — use `checkAvailability` + offload
- One output per call; one call at a time per pipeline
- WebGPU dtype limits (e.g. many paths use float32 where Python uses bfloat16)

---

## UI pattern

Load on click, disable during work, show status, revoke old object URLs:

See full page example in [recipes.md](recipes.md#complete-browser-page) and [AGENTS.md](https://github.com/huggingface/diffusers.js/blob/main/AGENTS.md#a-complete-page).

---

## Debugging checklist

```
- [ ] WebGPU available; page served localhost/HTTPS
- [ ] checkAvailability passed before from_pretrained
- [ ] model_id in SUPPORTED_MODELS
- [ ] User gesture before multi-GB download
- [ ] await each pipe() before next
- [ ] Gated model: token from user input only
- [ ] dispose() when switching models
- [ ] ModularPipeline: load_components / output: "images" where required
- [ ] Wan: num_frames shape (4 * floor(n/4) + 1); export_to_video fps 16
```

---

## Additional resources

- Task recipes (video, music, edit, upscale, LoRA): [recipes.md](recipes.md)
- Tables and links: [reference.md](reference.md)
- Type definitions: `node_modules/@huggingface/diffusers/index.d.ts`

When implementing, prefer AGENTS.md + `index.d.ts` over guessing option names.