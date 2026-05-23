---
name: mythic-eventing
license: Apache-2.0
description: >-
  Create and manage Mythic C2 eventing workflows (YAML/JSON/TOML) and event
  containers for custom functions, conditional checks, and intercepts. Use when
  the user mentions Mythic eventing, event groups, workflow triggers,
  callback_new automation, task_create steps, payload_create steps, run_as,
  custom_function, conditional_check, task_intercept, response_intercept,
  eventing containers, or GitHub Actions-style Mythic automation.
metadata:
  author: lum8rjack
  category: c2
  version: "3.3"
---

# Mythic Eventing

Automate Mythic operations with workflow files triggered by platform events. Modeled after GitHub Actions. Docs index: https://docs.mythic-c2.net/llms.txt

## What eventing does

Workflow files define **when** something runs (trigger) and **what** happens (steps). Mythic parses each upload into an `eventgroup` with `eventstep` entries. Each execution creates an `eventgroupinstance` and `eventstepinstance` records.

Upload workflows in the Mythic UI: **Eventing → New Event Groups** (YAML, JSON, or TOML).

Event containers (consuming services) extend workflows with Python/Go code for `custom_function`, `conditional_check`, `task_intercept`, and `response_intercept`. Install via Services → Consuming Services.

---

## Workflow file structure

Top-level fields:

| Field | Purpose |
|-------|---------|
| `name` | Workflow display name |
| `description` | What the workflow does |
| `trigger` | Event that starts the workflow |
| `trigger_data` | Filter/context for the trigger (optional) |
| `keywords` | Manual re-trigger keywords (optional) |
| `environment` | Global env vars for all steps |
| `run_as` | Operator context (`bot`, `self`, `trigger`, `lead`, or operator name) |
| `steps` | Ordered actions with dependencies |

Minimal example — auto-task `whoami` on new Poseidon callbacks:

```yaml
name: "whoami on new callbacks"
description: "automatically issue whoami on new callbacks"
trigger: callback_new
trigger_data:
  payload_types:
    - poseidon
keywords:
  - poseidon_callback
run_as: bot

steps:
  - name: "issue whoami"
    description: "run whoami on the new callback"
    inputs:
      CALLBACK_ID: env.display_id
      COMMAND: shell
    action: task_create
    action_data:
      callback_display_id: CALLBACK_ID
      params: whoami
      command_name: COMMAND
```

More examples: [workflow-examples.md](workflow-examples.md)

---

## Triggers

| Trigger | When it fires | `trigger_data` |
|---------|---------------|----------------|
| `manual` | Green play button in UI | — |
| `keyword` | Keyword + optional dict | Any extra context |
| `mythic_start` | Mythic server starts | — |
| `cron` | Schedule | `cron: "0 * * * *"` |
| `payload_build_start` | Payload build begins | `payload_types: [...]` (optional filter) |
| `payload_build_finish` | Payload build ends | `payload_types: [...]` |
| `task_create` | Task created (preprocessing) | — |
| `task_start` | Agent picks up task | — |
| `task_finish` | Task completes (any outcome) | — |
| `user_output` | Task returns new `user_output` | — |
| `file_download` | File download completes | — |
| `file_upload` | File upload to Mythic completes | — |
| `screenshot` | Screenshot download completes | — |
| `alert` | Agent sends alert | — |
| `callback_new` | New callback registered | `payload_types: [...]` |
| `task_intercept` | After task `opsec_post` | Requires `task_intercept` step |
| `response_intercept` | Before `user_output` saved to UI | Requires `response_intercept` step |

Filter Windows-only new callbacks:

```yaml
trigger: callback_new
trigger_data:
  payload_types:
    - apollo
    - merlin
```

Cron example:

```yaml
trigger: cron
trigger_data:
  cron: "0 9 * * 1"  # Mondays 9am — verify at crontab.guru
```

Full trigger reference: https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing/workflow-triggers

---

## Steps

Each step supports:

| Field | Purpose |
|-------|---------|
| `name` | Unique step name (used in `depends_on` and `step_name.output_key`) |
| `description` | Step description |
| `depends_on` | Step names that must finish first |
| `action` | Action type (see below) |
| `action_data` | Action-specific configuration |
| `inputs` | Values substituted into `action_data` |
| `outputs` | Values exported for later steps |
| `environment` | Per-step env vars |
| `continue_on_error` | Continue workflow if step fails (default: cancel) |

Steps run when dependencies complete. Use `depends_on` for multi-step chains (e.g. build payload → wrap payload → task callback).

---

## Step actions

| Action | Purpose | Completes when |
|--------|---------|----------------|
| `payload_create` | Build a payload | Build finishes (success or error) |
| `callback_create` | Register a callback | Callback created |
| `task_create` | Issue a task | Task finishes |
| `custom_function` | Run code in event container | Function returns |
| `conditional_check` | Decide whether to skip steps | Check returns |
| `task_intercept` | Block/allow task post-opsec | Intercept returns (requires `task_intercept` trigger) |
| `response_intercept` | Modify agent output before UI | Intercept returns (requires `response_intercept` trigger) |

### payload_create

Same data as exporting payload config from the Payloads page:

```yaml
action: payload_create
action_data:
  payload_type: apollo
  description: "test shellcode"
  selected_os: Windows
  filename: apollo.bin
  build_parameters:
    - name: output_type
      value: Shellcode
  c2_profiles:
    - c2_profile: http
      c2_profile_parameters:
        AESPSK: aes256_hmac
        callback_host: "https://192.168.1.10"
  commands:
    - shell
    - exit
outputs:
  PayloadUUID: uuid
```

Output keywords: `uuid`, `build_phase`, `id`

### task_create

```yaml
action: task_create
inputs:
  CALLBACK_ID: env.display_id
action_data:
  callback_display_id: CALLBACK_ID
  command_name: shell
  params: whoami
  # OR structured params:
  # params_dictionary:
  #   command: whoami
  payload_type: apollo        # required if command_augment name collision
  token: 0                    # callback token id, omit to skip
  parent_task_id: ""          # for subtasks
```

Output keywords: `status`, `params`, `original_params`, `command_name`, `display_id`, `token`, `parent_task_id`, `agent_task_id`

### custom_function / conditional_check

Requires an **eventing consuming container** online:

```yaml
action: custom_function
inputs:
  APIToken: mythic.apitoken
action_data:
  container_name: my_event_container
  function_name: do_something
```

`conditional_check` adds `steps: ["step to maybe skip", "another step"]` to `action_data`.

### task_intercept / response_intercept

Must match trigger type. One step per workflow must use the intercept action:

```yaml
trigger: task_intercept

steps:
  - name: opsec gate
    action: task_intercept
    action_data:
      container_name: my_event_container
```

---

## Inputs — wiring data between steps

Input values use `X.Y` format. Mythic resolves `X` as a keyword:

| Prefix | Resolves to |
|--------|-------------|
| `env.<field>` | Trigger environment (e.g. `env.display_id` on `callback_new`) |
| `upload.<filename>` | Agent file UUID for uploaded file |
| `download.<filename>` | Agent file UUID for downloaded file |
| `workflow.<filename>` | File attached to workflow (paperclip icon) |
| `mythic.apitoken` | Temporary API token for GraphQL scripting (valid for one step) |
| `<step_name>.<output_key>` | Output from a prior step |

Example — chain payload build into wrapper:

```yaml
steps:
  - name: "apollo bin"
    action: payload_create
    action_data:
      payload_type: apollo
      # ...
    outputs:
      PayloadUUID: uuid

  - name: "apollo service"
    depends_on:
      - "apollo bin"
    inputs:
      WRAPPER_UUID: "apollo bin.PayloadUUID"
    action: payload_create
    action_data:
      payload_type: service_wrapper
      wrapped_payload: WRAPPER_UUID
      # ...
```

Inspect available `env` fields: trigger the workflow, right-click a step → **View Details** → **Original and Instance Metadata**.

Input keys are substituted wherever they appear in `action_data` (use matching placeholder names like `CALLBACK_ID`).

---

## Outputs

Map friendly names to action-specific keywords:

```yaml
outputs:
  PayloadUUID: uuid      # payload_create keyword
  TaskDisplayId: display_id  # task_create keyword
  StaticValue: "literal string"
```

Reference prior outputs: `"apollo bin.PayloadUUID"`

---

## run_as — execution context

| Value | Runs as | Approval |
|-------|---------|----------|
| `bot` (default) | Operation bot account | Operation admin must approve |
| `self` | Uploader | — |
| `trigger` | Operator who triggered (or bot) | Each operator must consent |
| `lead` | Operation admin | Admin must approve |
| `<operator_name>` | Named operator | That operator (or admin for bots) must consent |

Omitting `run_as` defaults to `bot`. Bot accounts support block lists for command restrictions.

Docs: https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing/operator-context-run_as

---

## Event containers

Eventing consuming containers handle custom logic Mythic can't express in YAML alone.

Location: **Services → Consuming Services → eventing**

Register functions for:
- `custom_function` — arbitrary GraphQL/scripting via `mythic.apitoken`
- `conditional_check` — return whether to skip listed steps
- `task_intercept` — allow/block task after `opsec_post`
- `response_intercept` — modify `user_output` before operator sees it

The layered-square icon on a workflow turns red when required containers are offline.

Consuming containers overview: https://docs.mythic-c2.net/customizing/3.-consuming-containers

---

## UI workflow management

| UI element | Purpose |
|------------|---------|
| Green play | Manual/keyword trigger |
| Popout icon | Full step dependency graph |
| File icon | View backing workflow file |
| Paperclip | Attach files referenced via `workflow.<name>` |
| Layered square | Required consuming services status |

Disabled workflows won't start new instances. Deleted workflows are hidden by default.

---

## Debugging checklist

```
- [ ] Workflow file is valid YAML/JSON/TOML
- [ ] trigger matches required step action (intercept triggers need intercept steps)
- [ ] trigger_data filters match intended payload types
- [ ] run_as approved/consented as required
- [ ] Input placeholders match action_data keys exactly
- [ ] depends_on references correct step names
- [ ] Event container online for custom_function/conditional_check/intercepts
- [ ] Step "View Details" shows expected inputs/outputs/env
- [ ] mythic.apitoken used only within single step scope
```

---

## Additional resources

- Workflow YAML examples: [workflow-examples.md](workflow-examples.md)
- Doc links and tables: [reference.md](reference.md)
- Eventing overview: https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing
- Steps and actions: https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing/steps
- Workflow triggers: https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing/workflow-triggers
- Operator context: https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing/operator-context-run_as

Fetch targeted pages from https://docs.mythic-c2.net/llms.txt rather than guessing field names.
