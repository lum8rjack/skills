# Skills

Custom agent skills for specialized workflows. Each skill lives in its own directory under `skills/` with a `SKILL.md` file that guides the agent on when and how to apply it.

Add a skill with:

```bash
npx skills add lum8rjack/skills
```

## Available skills

| Skill | Overview |
|-------|----------|
| [mythic-c2-agent](skills/mythic-c2-agent/) | Build and customize Mythic C2 payload type Docker containers using Go and MythicContainer. Covers `mythic-cli` workflows, Dockerfile/Makefile patterns, public agent customization (`USE_BUILD_CONTEXT`), Go command definitions, and agent JSON message formats for checkin, get_tasking, post_response, and hooking features (downloads, uploads, file browser, etc.). |
| [mythic-eventing](skills/mythic-eventing/) | Create Mythic eventing workflows (YAML/JSON/TOML) to automate operations on triggers like `callback_new`, `task_finish`, and `cron`. Covers step actions (`task_create`, `payload_create`, intercepts), inputs/outputs, `run_as` operator context, and event consuming containers for custom functions and conditional checks. |
| [diffusers-js](skills/diffusers-js/) | Build in-browser image, video, and music apps with Hugging Face Diffusers.js and WebGPU. Covers install, `DiffusionPipeline` / `ModularPipeline`, supported models, LoRAs, memory/offload, progress/cancellation, and gated-model token handling. Based on the [Diffusers.js blog](https://huggingface.co/blog/diffusersjs) and [AGENTS.md](https://github.com/huggingface/diffusers.js/blob/main/AGENTS.md). |
