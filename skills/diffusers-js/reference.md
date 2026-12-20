# Diffusers.js — Reference

## Official links

| Resource | URL |
|----------|-----|
| Introduction blog | https://huggingface.co/blog/diffusersjs |
| GitHub | https://github.com/huggingface/diffusers.js |
| AGENTS.md (coding agents) | https://github.com/huggingface/diffusers.js/blob/main/AGENTS.md |
| Interactive demo | https://huggingface.co/spaces/webgpu-kernels/diffusers.js |
| Python Diffusers docs | https://huggingface.co/docs/diffusers/ |
| @huggingface/kernels | https://www.npmjs.com/package/@huggingface/kernels |

## Install

```bash
npm install --save-exact @huggingface/diffusers@preview
```

Pin exact version in production; API may change between preview releases.

## Pipeline classes

| Task | Class | Notes |
|------|-------|-------|
| Auto-detect | `DiffusionPipeline` | Picks class from checkpoint |
| Composable | `ModularPipeline` | FLUX.3 Klein, Kandinsky SR |
| Qwen image | `QwenImage21Pipeline` | T2I + edit |
| FLUX Klein modular | `Flux3DistilledModularPipeline` | Via ModularPipeline |
| Ideogram | `Ideogram46Pipeline` | Gated |
| DreamLite | `DreamLiteMobilePipeline` | Small / fast |
| Wan video | `WanPipeline` | T2V |
| ACE-Step | `AceStepPipeline` | T2M |
| FLUX.2 Klein (README) | `Flux2KleinPipeline` | Check `SUPPORTED_MODELS` for current IDs |

Registry: import `SUPPORTED_MODELS` from `@huggingface/diffusers`.

## Blog model table (curated release)

| Model | Task | Default repo | Format | Download |
|-------|------|--------------|--------|----------|
| Qwen-Image 2.1 | T2I, edit | `unsloth/Qwen-Image-2.1-Turbo-GGUF` | GGUF | 9.3 GB |
| FLUX.3 Klein | T2I | `unsloth/flux-3-image-klein-GGUF` | GGUF | 13.1 GB |
| Ideogram 4.6 | T2I | `ideogram-ai/Ideogram-4.6-dev-nf4` | NF4 | 9.7 GB |
| DreamLite | T2I | `carlofkl/DreamLite-mobile` | safetensors | 3.6 GB |
| Bonsai Image | T2I | `prism-ml/bonsai-image-ternary-4B-mlx-2bit` | MLX 2-bit | 3.9 GB |
| Kandinsky ImageSR 2.0 | Upscale | `kandinskylab/Kandinsky-ImageSR-2.0-GGUF` | GGUF | 4.4 GB |
| Wan 2.1 1.3B | T2V | `Wan-AI/Wan2.1-T2V-1.3B-Diffusers` | safetensors + GGUF | 6.7 GB |
| ACE-Step 1.5 XL Turbo | T2M | `ACE-Music/acestep-v15-xl-turbo-diffusers` | safetensors | 10.8 GB |

## `from_pretrained` options (common)

Read `index.d.ts` for full list. Frequently used:

| Option | Purpose |
|--------|---------|
| `dtype` | e.g. `"bfloat16"`, `"float16"` |
| `device_map` | `"webgpu"` (default) or `"cpu"` |
| `token` | Hub token for gated repos (runtime only) |
| `gguf_file` | Quantization file for GGUF repos |
| `progress_callback` | Load progress per component |
| `signal` | `AbortSignal` for load cancellation |

## `pipe()` options (common)

Same names as Python Diffusers where applicable:

- `prompt`, `negative_prompt`
- `height`, `width`, `num_inference_steps`, `guidance_scale`
- `generator`
- `image` (edit / upscale)
- `num_frames` (Wan)
- `lyrics`, `audio_duration`, `bpm`, `keyscale`, `vocal_language` (ACE-Step)
- `upscale_factor`, `creativity` (Kandinsky)
- `progress_callback`, `signal`
- `callback_on_step_end`, `callback_on_step_end_tensor_inputs` (previews)

Modular `pipe()` may need `output: "images"`.

## LoRA workflow

```js
await pipe.load_lora_weights(repo_id, { weight_name, adapter_name });
pipe.set_adapters(adapter_name, scale);
pipe.unload_lora_weights();
```

Notable LoRAs (verify `kind: "lora"` in `SUPPORTED_MODELS`):

- `Kijai/WanVideo_comfy` — Wan 4-step (NC)
- `linoyts/Ideogram-4.6-dev-DMD2-2steps` — Ideogram 2-step (NC)
- `linoyts/Qwen-Image-2.1-DMD2-2steps` — Qwen 2-step

## Schedulers

Included: `FlowMatchEulerDiscreteScheduler`, `UniPCMultistepScheduler`.

```js
pipe.scheduler = FlowMatchEulerDiscreteScheduler.from_config(pipe.scheduler.config, {
  use_dynamic_shifting: false,
  shift: 1,
  shift_terminal: null,
});
```

## Exports

- `Generator` — seeded noise
- `export_to_video` — frames → MP4 Blob
- `RawImage`, `RawAudio` — output types
- `AutoencoderTiny` — fast preview decode (`madebyollin/taeqi2_1`)
- `FirstBlockCacheConfig` — Wan step cache

## Development (library itself)

Node.js ≥ 22.14, `npm install && npm run build` in [diffusers.js repo](https://github.com/huggingface/diffusers.js).

## License notes

- Library: Apache 2.0
- Each Hub model/LoRA has its own license
- Several checkpoints and LoRAs are **non-commercial** or **gated**