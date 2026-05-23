# Mythic Go Agent Container — Reference

## Documentation index

Fetch all pages: https://docs.mythic-c2.net/llms.txt

### Container and definitions (Go)

| Topic | URL |
|-------|-----|
| Customizing public agents | https://docs.mythic-c2.net/customizing/customizing-public-agent |
| Payload type development | https://docs.mythic-c2.net/customizing/payload-type-development |
| Payload type definition | https://docs.mythic-c2.net/customizing/payload-type-development/payload-type-info/payload-type-definition |
| Adding commands | https://docs.mythic-c2.net/customizing/payload-type-development/adding-commands/commands |
| Create tasking | https://docs.mythic-c2.net/customizing/payload-type-development/create_tasking |
| Process response | https://docs.mythic-c2.net/customizing/payload-type-development/process-response |
| Command augment | https://docs.mythic-c2.net/customizing/4.-extending-agent-commands |
| Browser scripting | https://docs.mythic-c2.net/customizing/payload-type-development/browser-scripting |
| OPSEC checking | https://docs.mythic-c2.net/customizing/payload-type-development/opsec-checking |
| Dynamic build parameters | https://docs.mythic-c2.net/customizing/payload-type-development/payload-type-info/dynamic-build-parameters |
| Container syncing / versions | https://docs.mythic-c2.net/customizing/payload-type-development/payload-type-info/container-syncing |
| External VM as container | https://docs.mythic-c2.net/customizing/payload-type-development/payload-type-info/turning-a-vm-into-a-container |

### Agent JSON messages (implant code, any language)

| Topic | URL |
|-------|-----|
| **Skill reference: all JSON formats** | [message-formats.md](message-formats.md) |
| Agent message format (envelope) | https://docs.mythic-c2.net/customizing/payload-type-development/create_tasking/agent-side-coding/agent-message-format |
| Initial checkin | https://docs.mythic-c2.net/customizing/payload-type-development/create_tasking/agent-side-coding/initial-checkin |
| Get tasking | https://docs.mythic-c2.net/customizing/payload-type-development/create_tasking/agent-side-coding/action_get_tasking |
| Post response | https://docs.mythic-c2.net/customizing/payload-type-development/create_tasking/agent-side-coding/action-post_response |
| Hooking features (response keys) | https://docs.mythic-c2.net/customizing/hooking-features |
| File download JSON | https://docs.mythic-c2.net/customizing/hooking-features/download |
| File upload JSON | https://docs.mythic-c2.net/customizing/hooking-features/action-upload |
| File browser JSON | https://docs.mythic-c2.net/customizing/hooking-features/file-browser |
| Process list JSON | https://docs.mythic-c2.net/customizing/hooking-features/process_list |

### Templates and repos

| Resource | URL |
|----------|-----|
| Example Go container | https://github.com/MythicMeta/ExampleContainers (go_services) |
| External agent template | https://github.com/MythicMeta/Mythic_External_Agent |
| MythicContainer module | https://github.com/MythicMeta/MythicContainer |
| Agent overview / remote images | https://mythicmeta.github.io/overview/ |

---

## Why Go needs the Makefile pattern

During `docker build`, source is copied in and `make build` compiles the binary to `/main` (or `${BINARY_NAME}`).

At runtime, `InstalledServices/<name>` is bind-mounted to `/Mythic`, **overwriting** the compiled binary in the working directory. `make run` copies the pre-built binary from `/` back into `/Mythic` before executing.

If you skip copying to `/` during build, or run the binary directly from `/` instead of the working directory, path-relative files (agent_code, icons, etc.) break.

---

## Full Makefile with local debug

```makefile
BINARY_NAME?=main
DEBUG_LEVEL?="warning"
RABBITMQ_HOST?="127.0.0.1"
RABBITMQ_PASSWORD?="password from Mythic/.env"
MYTHIC_SERVER_HOST?="127.0.0.1"
MYTHIC_SERVER_GRPC_PORT?="17444"

build:
	go mod tidy
	go build -o ${BINARY_NAME} .
	cp ${BINARY_NAME} /

run:
	cp /${BINARY_NAME} .
	./${BINARY_NAME}

run_custom:
	DEBUG_LEVEL=${DEBUG_LEVEL} \
	RABBITMQ_HOST=${RABBITMQ_HOST} \
	RABBITMQ_PASSWORD=${RABBITMQ_PASSWORD} \
	MYTHIC_SERVER_HOST=${MYTHIC_SERVER_HOST} \
	MYTHIC_SERVER_GRPC_PORT=${MYTHIC_SERVER_GRPC_PORT} \
	./${BINARY_NAME}
```

---

## Remote image troubleshooting

Symptom: Go edits have no effect.

1. `<AGENT>_USE_BUILD_CONTEXT` must be `"true"` in `.env`
2. Check https://mythicmeta.github.io/overview/ for remote image default
3. `sudo ./mythic-cli build <agent>` — restart alone does not recompile Go
4. Confirm Dockerfile has `RUN make build` and `CMD make run`
5. Check for `.docker/Dockerfile` alternate template in the agent repo

---

## Installable repo structure

```
your-agent-repo/
├── Payload_Type/
│   └── your_agent/
│       ├── Dockerfile
│       ├── Makefile
│       ├── main.go
│       ├── go.mod
│       └── your_agent/agentfunctions/
├── agent_capabilities.json
└── config.json
```

Install: `sudo ./mythic-cli install github https://github.com/You/your-agent`

---

## AgentType values

| Constant | Use |
|----------|-----|
| `AgentTypeAgent` | Normal implant |
| `AgentTypeWrapper` | Wraps another payload |
| `AgentTypeCommandAugment` | Inject commands into existing callbacks |
| `AgentTypeService` | Third-party service, no C2 |

---

## PTTaskCreateTaskingMessageResponse fields

| Field | Purpose |
|-------|---------|
| `Success` / `Error` | Pass/fail preprocessing |
| `CommandName` | Agent sees different command name |
| `Completed` | Task never sent to agent |
| `TaskStatus` | UI status; `error: ...` shows red |
| `DisplayParams` | Human-friendly param display |
| `ReprocessAtNewCommandPayloadType` | Delegate to another agent's create_tasking |
| `CompletionFunctionName` | Run function on task completion |

---

## CommandAttribute fields

| Field | Meaning |
|-------|---------|
| `Builtin` | Always loaded, can't deselect at build |
| `SuggestedCommand` | Pre-selected at build; auto-loaded for augments |
| `LoadOnly` | Loaded at runtime, not at build |
| `SpawnAndInjectable` | Can inject into another process |
| `SupportedOS` | Filter by OS |
| `FilterByBuildParameter` | Show only when build param matches |

---

## MythicContainer services

Pass only the services your container provides to `StartAndRunForever`:

```go
MythicContainer.StartAndRunForever([]MythicContainer.MythicServices{
	MythicContainer.MythicServicePayload,           // payload type
	// MythicContainer.MythicServiceC2,             // C2 profile
	// MythicContainer.MythicServiceTranslationContainer,
	// MythicContainer.MythicServiceWebhook,
	// MythicContainer.MythicServiceLogger,
})
```

---

## Message flow (operator → agent)

1. Operator submits command
2. Command parameters parsed/validated
3. `TaskFunctionCreateTasking` preprocesses (RPC, transforms)
4. Task queued via C2
5. Agent retrieves via `get_tasking`
6. Agent executes, `post_response` returns output
7. `TaskFunctionProcessResponse` (optional) registers structured data

Diagram: https://docs.mythic-c2.net/message-flow/operator-submits-tasking

---

## Publishing to MythicMeta

- PR to https://github.com/MythicMeta/overview/blob/main/agent_repos.txt
- Populate `agent_capabilities.json` for the agent matrix
