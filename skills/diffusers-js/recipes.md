# Diffusers.js — Recipes

Seeded examples for common tasks. Sources: [blog](https://huggingface.co/blog/diffusersjs), [AGENTS.md](https://github.com/huggingface/diffusers.js/blob/main/AGENTS.md).

---

## Complete browser page

```html
<button id="run">Generate</button>
<p id="status"></p>
<img id="output" alt="">

<script type="module">
  import { DiffusionPipeline, Generator } from "@huggingface/diffusers";

  const model_id = "prism-ml/bonsai-image-ternary-4B-mlx-2bit";
  const [button, status, output] = ["run", "status", "output"].map((id) => document.getElementById(id));
  let pipe = null;

  button.onclick = async () => {
    button.disabled = true;
    try {
      if (!pipe) {
        const { ok, reason } = await DiffusionPipeline.checkAvailability(model_id);
        if (!ok) throw new Error(reason);
        status.textContent = "Loading model…";
        pipe = await DiffusionPipeline.from_pretrained(model_id, {
          progress_callback: ({ component, loaded, total }) => {
            if (loaded !== undefined && total) {
              status.textContent = `Loading ${component}: ${Math.round((100 * loaded) / total)}%`;
            }
          },
        });
      }
      status.textContent = "Generating…";
      const { images } = await pipe({
        prompt: "An icy Bonsai tree, in a rainy forest with snowy mountains in the background, photo realistic",
        height: 1024,
        width: 1024,
        num_inference_steps: 4,
        generator: new Generator().manual_seed(0),
        progress_callback: (stage, step, total) => {
          if (stage === "denoise" && step !== undefined) status.textContent = `Step ${step} of ${total}`;
        },
      });
      const next = URL.createObjectURL(await images[0].toBlob());
      if (output.src) URL.revokeObjectURL(output.src);
      output.src = next;
      status.textContent = "Done";
    } catch (error) {
      status.textContent = error instanceof Error ? error.message : String(error);
    } finally {
      button.disabled = false;
    }
  };
</script>
```

---

## Read image from file input

```js
const bitmap = await createImageBitmap(input.files[0]);
const context = new OffscreenCanvas(bitmap.width, bitmap.height).getContext("2d");
context.drawImage(bitmap, 0, 0);
const picture = context.getImageData(0, 0, bitmap.width, bitmap.height);
```

Use `picture` or a prior `images[0]` as `image` in Qwen edit calls. Refer to inputs as "Picture 1", "Picture 2", … in the prompt.

---

## Qwen-Image 2.1 — generate and edit

```js
import { Generator, QwenImage21Pipeline } from "@huggingface/diffusers";

const pipe = await QwenImage21Pipeline.from_pretrained("unsloth/Qwen-Image-2.1-Turbo-GGUF");
// Smaller quant: { gguf_file: "qwen-image-2.1-turbo-Q3_K_M.gguf" }

const { images } = await pipe({
  prompt: "A lighthouse on a cliff at dusk, oil painting",
  height: 1024,
  width: 1024,
  generator: new Generator().manual_seed(0),
});

const { images: edited } = await pipe({
  prompt: "Turn Picture 1 into a watercolor painting",
  image: picture,
  generator: new Generator().manual_seed(0),
});
```

---

## Qwen — 2-step DMD2 LoRA

```js
import { FlowMatchEulerDiscreteScheduler, Generator, QwenImage21Pipeline } from "@huggingface/diffusers";

const pipe = await QwenImage21Pipeline.from_pretrained("unsloth/Qwen-Image-2.1-GGUF");
await pipe.load_lora_weights("linoyts/Qwen-Image-2.1-DMD2-2steps", {
  weight_name: "pytorch_lora_weights_v1_5.safetensors",
  adapter_name: "dmd2",
});
pipe.scheduler = FlowMatchEulerDiscreteScheduler.from_config(pipe.scheduler.config, {
  use_dynamic_shifting: false,
  shift: 1,
  shift_terminal: null,
});

const { images } = await pipe({
  prompt: "A red kite over a lake",
  image: sketch, // optional edit
  num_inference_steps: 2,
  generator: new Generator().manual_seed(0),
});

pipe.set_adapters("dmd2", 0.8);
pipe.unload_lora_weights();
```

---

## FLUX.3 Klein (modular)

```js
import { Generator, ModularPipeline } from "@huggingface/diffusers";

const pipe = await ModularPipeline.from_pretrained("unsloth/flux-3-image-klein-GGUF");
await pipe.load_components();

const [image] = await pipe({
  prompt: "A quiet street in Kyoto in autumn, red maple leaves, wooden houses, soft evening light, film photo",
  generator: new Generator().manual_seed(0),
  output: "images",
});
```

---

## Ideogram 4.6 (gated + optional 2-step LoRA)

User accepts license on Hub; token at runtime only:

```js
import { Generator, Ideogram46Pipeline } from "@huggingface/diffusers";

const pipe = await Ideogram46Pipeline.from_pretrained("ideogram-ai/Ideogram-4.6-dev-nf4", {
  token: tokenInput.value,
});

const prompt = "A neon sign that reads 'Open Late' in the window of a rainy diner at night";
const { images } = await pipe({
  prompt,
  height: 1024, // much faster than default 2048
  width: 1024,
  generator: new Generator().manual_seed(0),
});

await pipe.load_lora_weights("linoyts/Ideogram-4.6-dev-DMD2-2steps");
const { images: fast } = await pipe({ prompt, height: 1024, width: 1024, num_inference_steps: 2 });
```

---

## DreamLite

```js
import { DreamLiteMobilePipeline, Generator } from "@huggingface/diffusers";

const pipe = await DreamLiteMobilePipeline.from_pretrained("carlofkl/DreamLite-mobile");
const { images } = await pipe({
  prompt: "A lighthouse on a cliff at dusk, oil painting",
  generator: new Generator().manual_seed(0),
});
```

---

## Kandinsky ImageSR 2.0 upscale

```js
import { ModularPipeline } from "@huggingface/diffusers";

const pipe = await ModularPipeline.from_pretrained("kandinskylab/Kandinsky-ImageSR-2.0-GGUF", {
  device_map: "cpu",
  dtype: "bfloat16",
});
pipe.enable_model_cpu_offload();

const [upscaled] = await pipe({
  image: picture,
  upscale_factor: 4, // 1, 2, or 4
  creativity: 4,     // 0–8
});
```

---

## Wan 2.1 text-to-video

```js
import { Generator, WanPipeline, export_to_video } from "@huggingface/diffusers";

const pipe = await WanPipeline.from_pretrained("Wan-AI/Wan2.1-T2V-1.3B-Diffusers");
await pipe.load_lora_weights("Kijai/WanVideo_comfy"); // CausVid, NC

const { frames } = await pipe({
  prompt: "A red fox trots across fresh snow in a quiet birch forest, camera tracking at eye level",
  height: 480,
  width: 832,
  num_frames: 81,
  num_inference_steps: 4,
  guidance_scale: 1,
  generator: new Generator().manual_seed(0),
});

const videoBlob = await export_to_video(frames[0], undefined, 16);
video.src = URL.createObjectURL(videoBlob);
```

Without LoRA: ~30 steps, `guidance_scale: 5`. Smaller resolution / fewer frames = faster.

---

## ACE-Step 1.5 text-to-music

```js
import { AceStepPipeline, Generator } from "@huggingface/diffusers";

const pipe = await AceStepPipeline.from_pretrained("ACE-Music/acestep-v15-xl-turbo-diffusers");
const { audios } = await pipe({
  prompt: "Intimate indie folk ballad, fingerpicked acoustic guitar, warm male vocals",
  lyrics: "[Verse]\nThe kettle hums a quiet tune\n\n[Chorus]\nSo leave the porch light on for me",
  audio_duration: 60,
  bpm: 76,
  keyscale: "D major",
  vocal_language: "en",
  generator: new Generator().manual_seed(0),
});

audio.src = URL.createObjectURL(audios[0].toBlob());
```

---

## CPU offload patterns

**Repeated gen (fits in GPU):**

```js
const pipe = await DiffusionPipeline.from_pretrained(model_id);
```

**Defer uploads (Qwen text-only first):**

```js
const pipe = await DiffusionPipeline.from_pretrained("unsloth/Qwen-Image-2.1-Turbo-GGUF", {
  device_map: "cpu",
});
```

**Tight VRAM — offload + optional keep transformer resident:**

```js
const pipe = await DiffusionPipeline.from_pretrained("prism-ml/bonsai-image-ternary-4B-mlx-2bit", {
  device_map: "cpu",
});
pipe._exclude_from_cpu_offload = ["transformer"];
pipe.enable_model_cpu_offload();
```