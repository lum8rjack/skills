# Mythic Eventing — Reference

## Documentation

| Topic | URL |
|-------|-----|
| Eventing overview | https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing |
| Workflow triggers | https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing/workflow-triggers |
| Steps and actions | https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing/steps |
| Operator context (run_as) | https://docs.mythic-c2.net/customizing/3.-consuming-containers/eventing/operator-context-run_as |
| Consuming containers | https://docs.mythic-c2.net/customizing/3.-consuming-containers |
| Mythic scripting / GraphQL | https://docs.mythic-c2.net/scripting/home |
| Hasura / GraphQL API | https://docs.mythic-c2.net/scripting/hasura |
| Event feed (UI) | https://docs.mythic-c2.net/operational-pieces/event-feed |
| Operators and bots | https://docs.mythic-c2.net/operators |

Docs index: https://docs.mythic-c2.net/llms.txt

---

## Data model

| Entity | Purpose |
|--------|---------|
| `eventgroup` | Uploaded workflow definition (references backing file via `file_id`) |
| `eventstep` | Parsed step from workflow file |
| `eventgroupinstance` | Single execution of a workflow |
| `eventstepinstance` | Single execution of a step within an instance |

---

## Workflow file formats

Supported: **YAML**, **JSON**, **TOML**

Required top-level keys: `name`, `trigger`, `steps`

Common optional keys: `description`, `trigger_data`, `keywords`, `environment`, `run_as`

---

## All triggers

| Trigger | `trigger_data` keys |
|---------|---------------------|
| `manual` | — |
| `keyword` | Any dict (passed as env context) |
| `mythic_start` | — |
| `cron` | `cron` (cron expression string) |
| `payload_build_start` | `payload_types` (optional list) |
| `payload_build_finish` | `payload_types` (optional list) |
| `task_create` | — |
| `task_start` | — |
| `task_finish` | — |
| `user_output` | — |
| `file_download` | — |
| `file_upload` | — |
| `screenshot` | — |
| `alert` | — |
| `callback_new` | `payload_types` (optional list) |
| `task_intercept` | — (requires `task_intercept` step) |
| `response_intercept` | — (requires `response_intercept` step) |

Empty `payload_types` list = trigger for all payload types.

---

## All step actions

| Action | `action_data` keys |
|--------|-------------------|
| `payload_create` | `payload_type`, `selected_os`, `filename`, `description`, `build_parameters[]`, `c2_profiles[]`, `commands[]`, `wrapped_payload` |
| `callback_create` | `payload_uuid`, `c2_profile`, crypto keys, host/user/pid/os/domain/architecture fields |
| `task_create` | `callback_display_id`, `command_name`, `params` or `params_dictionary`, `payload_type`, `token`, `parent_task_id`, interactive fields |
| `custom_function` | `container_name`, `function_name` |
| `conditional_check` | `container_name`, `function_name`, `steps[]` |
| `task_intercept` | `container_name` |
| `response_intercept` | `container_name` |

---

## Input resolution keywords

| Pattern | Source |
|---------|--------|
| `env.<key>` | Trigger event environment |
| `upload.<filename>` | Uploaded file agent_file_id |
| `download.<filename>` | Downloaded file agent_file_id |
| `workflow.<filename>` | Workflow-attached file agent_file_id |
| `mythic.apitoken` | Ephemeral API token for current step |
| `<step>.<output>` | Prior step output key |

If `X.Y` doesn't match a keyword and `X` isn't a step name, the literal string is used.

---

## Output keywords by action

### payload_create

| Keyword | Returns |
|---------|---------|
| `uuid` | Payload UUID |
| `build_phase` | Build phase string |
| `id` | Payload int ID |

### task_create

| Keyword | Returns |
|---------|---------|
| `status` | Task status string |
| `params` | Params sent to agent |
| `original_params` | Original operator params |
| `command_name` | Command name |
| `display_id` | Task display ID |
| `token` | Token ID |
| `parent_task_id` | Parent task ID |
| `agent_task_id` | Agent-visible task UUID |

### callback_create

| Keyword | Returns |
|---------|---------|
| `display_id` | Callback display ID |
| `agent_callback_id` | Agent callback UUID |
| `id` | Callback int ID |

---

## run_as values

| Value | Behavior |
|-------|----------|
| *(omitted)* | Same as `bot` |
| `bot` | Operation bot; admin approval required |
| `self` | Workflow uploader |
| `trigger` | Triggering operator; per-operator consent |
| `lead` | Operation admin; admin approval |
| `<name>` | Specific operator; that operator must consent |

---

## Event container types (consuming services)

| Type | Purpose |
|------|---------|
| `eventing` | custom_function, conditional_check, intercepts |
| `webhook` | Slack/Discord notifications |
| `logging` | SIEM/file logging |
| `auth` | SSO/LDAP login extensions |

Eventing workflows only need **eventing** containers for custom code steps.

---

## payload_create action_data detail

```yaml
action_data:
  payload_type: string          # required
  selected_os: string           # required
  filename: string
  description: string
  wrapped_payload: uuid         # for wrapper payloads
  build_parameters:
    - name: string
      value: string
  c2_profiles:
    - c2_profile: string
      c2_profile_parameters:
        KEY: value
  commands:                     # optional command list
    - shell
    - exit
```

Export an existing payload config from the Payloads page to get a valid starting template.

---

## task_create action_data detail

```yaml
action_data:
  callback_display_id: int      # callback display id
  command_name: string
  params: string                # raw param string OR use params_dictionary
  params_dictionary:
    key: value
  parameter_group_name: string
  payload_type: string          # for command_augment disambiguation
  token: int                    # omit to not use a token
  parent_task_id: string
  is_interactive_task: bool
  interactive_task_type: int
```

---

## callback_create action_data detail

```yaml
action_data:
  payload_uuid: string
  c2_profile: string
  encryption_key: base64
  decryption_key: base64
  crypto_type: string
  user: string
  host: string
  pid: int
  ip: string
  ips: [string]
  external_ip: string
  os: string
  domain: string
  architecture: string
  description: string
  process_name: string
  extra_info: string
  sleep_info: string
```

---

## Intercept constraints

| Trigger | Required step action | Container requirement |
|---------|---------------------|----------------------|
| `task_intercept` | At least one `task_intercept` step | One intercept handler per container |
| `response_intercept` | At least one `response_intercept` step | One intercept handler per container |

Intercept steps cannot be used with mismatched triggers.

---

## Common env fields (callback_new)

Inspect via step **View Details** after a test run. Typical fields include callback metadata from the triggering event — commonly `display_id`, `uuid`, host/user/os fields depending on trigger type.

Always verify available fields for your trigger by running once and inspecting instance metadata.

---

## Workflow lifecycle states

| State | Behavior |
|-------|----------|
| Active | Can spawn new instances |
| Disabled | Visible but no new instances |
| Deleted | Hidden by default, no new instances |

---

## Related Mythic concepts

- **Block lists** — restrict bot-issued commands when `run_as: bot`
- **Keywords** — re-trigger workflows manually or from other automation
- **Paperclip files** — binary assets for upload/task steps without pre-staging in Mythic Files
- **GraphQL scripting** — `mythic.apitoken` enables full API access within a single step
