---
name: mythic-c2-agent
license: Apache-2.0
description: >-
  Build and customize Mythic C2 payload type Docker containers using Go and
  MythicContainer, including agent JSON message formats for checkin, get_tasking,
  post_response, downloads, uploads, and hooking features. Use when the user
  mentions Mythic Go agents, MythicContainer, agent message format, tasking JSON,
  post_response format, mythic_go_base, Go payload types, forking Go agents,
  mythic-cli build, InstalledServices, USE_BUILD_CONTEXT, or local Go changes
  not appearing after rebuild.
metadata:
  author: lum8rjack
  category: c2
  version: "3.3"
---

# Mythic C2 Go Agent Container

Guide for building and customizing Mythic payload type containers with Go (`github.com/MythicMeta/MythicContainer`). Docs index: https://docs.mythic-c2.net/llms.txt

This skill covers the **Go container layer** (definitions, commands, builder, Docker). Agent implant code can be any language; container definitions here are Go-only.

## Pick a path first

| Goal | Path |
|------|------|
| Modify an existing public Go agent | [Customize public agent](#customize-a-public-agent) |
| Build a new Go container from scratch | [New container workflow](#new-container-workflow) |
| Add shared commands to existing agents | [Command augment](#command-augment-containers) |

Before writing code, confirm:
- Agent/service name is **lowercase** (Docker rejects capitals)
- Whether the agent uses a remote image: https://mythicmeta.github.io/overview/
- Which base image fits: `mythic_go_base`, `mythic_go_macos`, or `mythic_go_dotnet`

Start from [ExampleContainers/go_services](https://github.com/MythicMeta/ExampleContainers) or the [External Agent template](https://github.com/MythicMeta/Mythic_External_Agent).

---

## Customize a public agent

Local Go edits are ignored when Mythic pulls a pre-built remote image.

### 1. Check `.env` variables

```env
MERLIN_USE_BUILD_CONTEXT="true"
MERLIN_USE_VOLUME="false"
MERLIN_REMOTE_IMAGE="ghcr.io/mythicagents/merlin:v..."
```

| Variable | Default | Effect |
|----------|---------|--------|
| `*_USE_BUILD_CONTEXT` | `false` | `false` = remote image, **local changes ignored**. Set `true` to build from local `Dockerfile`. |
| `*_USE_VOLUME` | `false` | `false` = bind-mount `InstalledServices/<name>` → `/Mythic`. `true` = Docker volume. |
| `*_REMOTE_IMAGE` | pre-built URL | Used when `USE_BUILD_CONTEXT=false`. |

### 2. Rebuild after enabling local builds

```env
<AGENT>_USE_BUILD_CONTEXT="true"
<AGENT>_USE_VOLUME="false"
```

```bash
sudo ./mythic-cli build <agent_name>
sudo ./mythic-cli logs <agent_name>
```

Go containers **must** recompile on every image build. After code changes, always run `mythic-cli build` — restarting alone is not enough.

### 3. Verify Dockerfile + Makefile

The bind-mount at `/Mythic` overwrites compiled binaries in the working directory. The standard pattern compiles during `docker build`, copies the binary to `/`, then copies it back on container start. See [Makefile pattern](#makefile-and-dockerfile).

Blog: https://medium.com/@its_a_feature_/agent-customization-in-mythic-tailoring-tools-for-red-team-needs-1746fd02177f

---

## New container workflow

```bash
# 1. Copy Payload_Type/<agent> → Mythic/InstalledServices/
sudo ./mythic-cli add <agent_name>
sudo ./mythic-cli build <agent_name>
sudo ./mythic-cli start <agent_name>
sudo ./mythic-cli logs <agent_name>
```

Or install from a repo:

```bash
sudo ./mythic-cli install github https://github.com/YourOrg/your-agent
```

### Required layout

```
Mythic/InstalledServices/<agent_name>/   # bind-mounted at /Mythic
├── Dockerfile
├── Makefile
├── main.go
├── go.mod / go.sum
└── <agent>/agentfunctions/
    ├── builder.go              # PayloadType definition + BuildFunction
    ├── <command>.go            # One file per command
    └── *.js                    # Browser scripts (optional)
└── <agent>/agent_code/         # Implant source (any language)
```

Repo install format: entire folder under `Payload_Type/` per the External Agent template.

---

## Makefile and Dockerfile

Go compiles to a binary; the source bind-mount discards build artifacts in `/Mythic`. Use this pattern:

**Makefile**

```makefile
BINARY_NAME?=main

build:
	go mod tidy
	go build -o ${BINARY_NAME} .
	cp ${BINARY_NAME} /

run:
	cp /${BINARY_NAME} .
	./${BINARY_NAME}
```

**Dockerfile**

```dockerfile
FROM itsafeaturemythic/mythic_go_base:latest
WORKDIR /Mythic/
COPY [".", "."]
RUN make build
CMD make run
```

### Base images

| Image | Use when |
|-------|----------|
| `itsafeaturemythic/mythic_go_base` | Default Go container |
| `itsafeaturemythic/mythic_go_macos` | Building macOS payloads |
| `itsafeaturemythic/mythic_go_dotnet` | Go + .NET tooling |

Container versions: https://docs.mythic-c2.net/customizing/payload-type-development/payload-type-info/container-syncing

---

## main.go entry point

Strip example services down to payload type only, then wire up your agent package:

```go
package main

import (
	myAgent "GoServices/my_agent/agentfunctions"
	"github.com/MythicMeta/MythicContainer"
)

func main() {
	myAgent.Initialize()
	MythicContainer.StartAndRunForever([]MythicContainer.MythicServices{
		MythicContainer.MythicServicePayload,
	})
}
```

Each command/builder file registers via `init()` or an explicit `Initialize()` that calls `agentstructs.AllPayloadData.Get("name").AddPayloadDefinition(...)` or `AddCommand(...)`.

---

## Payload type definition

```go
package agentfunctions

import agentstructs "github.com/MythicMeta/MythicContainer/agent_structs"

var payloadDefinition = agentstructs.PayloadType{
	Name:          "myagent",
	FileExtension: "bin",
	Author:        "@you",
	SupportedOS:   []string{agentstructs.SUPPORTED_OS_LINUX},
	Description:   "My agent",
	AgentType:     agentstructs.AgentTypeAgent,
	MessageFormat: agentstructs.MessageFormatJSON,
	BuildParameters: []agentstructs.BuildParameter{ /* ... */ },
	C2Profiles:      []string{"http"},
	BuildFunction: func(payloadData *agentstructs.PayloadBuildMessage) agentstructs.PayloadBuildResponse {
		response := agentstructs.PayloadBuildResponse{Status: agentstructs.BuildStatusSuccess}
		// compile implant, set response.Payload
		return response
	},
}

func Initialize() {
	agentstructs.AllPayloadData.Get("myagent").AddPayloadDefinition(payloadDefinition)
}
```

Key fields: `SupportsDynamicLoading`, `WrappedPayloads`, `C2ParameterDeviations`, `BuildSteps`.

Docs: https://docs.mythic-c2.net/customizing/payload-type-development/payload-type-info/payload-type-definition

---

## Commands

Each command is a Go struct registered in `Initialize()`:

```go
var myCommand = agentstructs.Command{
	Name:                "mycommand",
	HelpString:          "mycommand [args]",
	Description:         "Does something",
	Version:             1,
	MitreAttackMappings: []string{"T1059"},
	SupportedUIFeatures: []string{},
	CommandAttributes: agentstructs.CommandAttribute{
		SupportedOS:         []string{agentstructs.SUPPORTED_OS_LINUX},
		SuggestedCommand:    true,
	},
	TaskFunctionCreateTasking: func(taskData *agentstructs.PTTaskMessageAllData) agentstructs.PTTaskCreateTaskingMessageResponse {
		response := agentstructs.PTTaskCreateTaskingMessageResponse{
			Success: true,
			TaskID:  taskData.Task.ID,
		}
		// response.CommandName = "other_cmd"  // alias
		return response
	},
	TaskFunctionProcessResponse: func(taskData *agentstructs.PTTaskMessageAllData, response []byte) agentstructs.PTTaskProcessResponseMessageResponse {
		return agentstructs.PTTaskProcessResponseMessageResponse{
			Success: true,
			TaskID:  taskData.Task.ID,
		}
	},
}

func init() {
	agentstructs.AllPayloadData.Get("myagent").AddCommand(myCommand)
}
```

Docs: https://docs.mythic-c2.net/customizing/payload-type-development/adding-commands/commands

When defining a command, specify both:
1. The **tasking JSON** the agent receives in `get_tasking` → `tasks[].parameters` (a JSON **string**)
2. The **response JSON** the agent sends in `post_response` → `responses[]`

See [message-formats.md](message-formats.md) for full request/response examples per action type.

---

## Agent JSON message formats

All agent traffic shares one envelope, then varies by `action` and response hook keys.

### Envelope

```
base64( UUID + EncBlob( JSON({ "action": "...", ... }) ) )
```

| UUID phase | When |
|------------|------|
| `payloadUUID` | First message (checkin / staging) |
| `tempUUID` | Mid-staging (RSA EKE) |
| `callbackUUID` | All traffic after successful checkin |

Set `MessageFormat: agentstructs.MessageFormatJSON` in the payload definition unless using a translation container.

### Core actions

**checkin** (agent → Mythic, outer UUID = payloadUUID):

```json
{"action":"checkin","uuid":"<payload-uuid>","user":"bob","host":"host","pid":1234,"os":"Linux","architecture":"x64"}
```

Mythic responds with `{"action":"checkin","id":"<callback-uuid>","status":"success"}`. Use `id` as outer UUID thereafter.

**get_tasking** (agent → Mythic):

```json
{"action":"get_tasking","tasking_size":1}
```

Mythic responds:

```json
{
  "action": "get_tasking",
  "tasks": [{
    "command": "shell",
    "parameters": "{\"command\":\"whoami\"}",
    "id": "<task-uuid>",
    "timestamp": 1578706611.324671
  }]
}
```

`parameters` is always a **string** containing JSON — the agent must parse it.

**post_response** (agent → Mythic):

```json
{
  "action": "post_response",
  "responses": [{
    "task_id": "<task-uuid>",
    "user_output": "output here",
    "completed": true,
    "status": "success"
  }]
}
```

Mythic responds with per-task `{"task_id":"...","status":"success"}` entries.

### Common response hooks (inside `responses[]`)

| Feature | Key | Doc section |
|---------|-----|-------------|
| File download | `download` | Register + chunked transfer |
| File upload pull | `upload` | Agent requests chunks from Mythic |
| Screenshot | `download` + `is_screenshot:true` | Same as download |
| File browser | `file_browser` | Structured listing |
| Process list | `processes` | Array of process objects |
| Credentials | `credentials` | Array with `credential_type` |
| Artifacts | `artifacts` | Array with `base_artifact` |
| Load/unload cmds | `commands` | `{"action":"add","cmd":"shell"}` |
| Keylog | `keylogs` | user/window_title/keystrokes |
| P2P routing | `edges` | add/remove connections |
| P2P forwarding | `delegates` | Nested agentMessages |

Full schemas, multi-step flows (download/upload chunking), file browser tasking JSON, and validation checklist: **[message-formats.md](message-formats.md)**

---

## Create tasking

`TaskFunctionCreateTasking` runs after argument parsing, before the agent receives the task:

- Transform args via `taskData.Args`
- Alias: `response.CommandName = "ls"`
- Complete without agent: set `Completed` handling via response fields
- RPC: `mythicrpc` package (files, credentials, subtasks)
- Delegate: `response.ReprocessAtNewCommandPayloadType = "apollo"`

Context: `taskData.Task`, `taskData.Callback`, `taskData.Payload`, `taskData.BuildParameters`, `taskData.C2Profiles`, `taskData.PayloadType`, `taskData.CommandPayloadType`.

Docs: https://docs.mythic-c2.net/customizing/payload-type-development/create_tasking

---

## Command augment containers

Inject commands into existing callbacks without building a new implant:

```go
var payloadDefinition = agentstructs.PayloadType{
	Name:        "my_augment",
	AgentType:   agentstructs.AgentTypeCommandAugment,
	SupportedOS: []string{agentstructs.SUPPORTED_OS_MACOS},
	// No BuildFunction
}
```

Wrap an existing agent command in `TaskFunctionCreateTasking`:

```go
response.CommandName = "execute_assembly"
response.ReprocessAtNewCommandPayloadType = "apollo"
```

Docs: https://docs.mythic-c2.net/customizing/4.-extending-agent-commands

---

## Local dev without Docker

Use Makefile env overrides to connect to a local Mythic instance:

```makefile
run_custom:
	DEBUG_LEVEL="debug" \
	RABBITMQ_HOST="127.0.0.1" \
	RABBITMQ_PASSWORD="<from Mythic/.env>" \
	MYTHIC_SERVER_HOST="127.0.0.1" \
	MYTHIC_SERVER_GRPC_PORT="17444" \
	./${BINARY_NAME}
```

Remote host: set `MYTHIC_RABBITMQ_LISTEN_LOCALHOST_ONLY=false` in Mythic `.env`, share `rabbitmq_password`, restart Mythic.

---

## Debugging checklist

```
- [ ] Agent name is lowercase
- [ ] Service in Mythic/InstalledServices/<name>
- [ ] *_USE_BUILD_CONTEXT=true for local edits
- [ ] Dockerfile runs `make build`; Makefile copies binary to /
- [ ] Rebuilt after changes: mythic-cli build <name> (not just restart)
- [ ] Container running: mythic-cli status
- [ ] Logs clean: mythic-cli logs <name>
- [ ] Commands registered in init()/Initialize()
- [ ] go.mod requires github.com/MythicMeta/MythicContainer
```

Common errors: https://docs.mythic-c2.net/common-errors

---

## mythic-cli quick reference

| Command | Purpose |
|---------|---------|
| `install github <url>` | Clone and install agent |
| `add <name>` | Add InstalledServices folder to docker-compose |
| `build <name>` | Build/rebuild Docker image (required after Go changes) |
| `start <name>` | Start container |
| `logs <name>` | Last 500 log lines |
| `status` | Show running services |

---

## Additional resources

- JSON request/response formats per command: [message-formats.md](message-formats.md)
- Go patterns and doc links: [reference.md](reference.md)
- Public agent customization: https://docs.mythic-c2.net/customizing/customizing-public-agent
- Payload type development: https://docs.mythic-c2.net/customizing/payload-type-development
- Agent message format: https://docs.mythic-c2.net/customizing/payload-type-development/create_tasking/agent-side-coding/agent-message-format
- Hooking features: https://docs.mythic-c2.net/customizing/hooking-features

Fetch targeted pages from https://docs.mythic-c2.net/llms.txt rather than guessing APIs.
