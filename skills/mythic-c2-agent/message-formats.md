# Mythic Agent JSON Message Formats

All agent messages use the same outer envelope. The inner JSON varies by `action` and by response hook keys. Docs: https://docs.mythic-c2.net/customizing/payload-type-development/create_tasking/agent-side-coding/agent-message-format

---

## Outer envelope

Every message sent to `/agent_message` via the C2 profile:

```
base64( UUID + EncBlob( JSON({ "action": "...", ... }) ) )
```

| Component | Notes |
|-----------|-------|
| `UUID` | 36-char UUIDv4 string, or 16-byte big-endian binary. Outer UUID tells Mythic how to decrypt/route. |
| `EncBlob` | Encrypted JSON (AES256-HMAC typical) or plaintext if C2 crypto is `none`. |
| `JSON` | Inner message body. Always includes `"action"`. |

**UUID phases**

| Outer UUID | Meaning |
|------------|---------|
| `payloadUUID` | First execution; Mythic looks up payload + AESPSK |
| `tempUUID` | Staging in progress (RSA EKE) |
| `callbackUUID` | Established callback; all post-checkin traffic |

**AES256-HMAC details** (when enabled): PKCS7 padding, CBC mode, 16 random IV bytes, final blob = `IV + Ciphertext + HMAC(SHA256 over IV+Ciphertext)`.

**Custom formats**: only requirements are base64 encoding and UUID as first bytes. Use a translation container to convert custom formats back to Mythic JSON.

---

## Actions overview

| Action | Direction | Purpose |
|--------|-----------|---------|
| `staging_rsa` | Agent → Mythic | RSA key exchange (Poseidon-style staging) |
| `checkin` | Agent → Mythic | Register callback |
| `get_tasking` | Agent → Mythic | Fetch tasks (+ optional inline responses) |
| `post_response` | Agent → Mythic | Submit task output (no new tasks returned) |

`get_tasking` can also carry `responses`, `socks`, `rpfwd`, `edges`, `alerts`, `interactive`, and `delegates` — useful to avoid separate poll + response messages per sleep cycle.

---

## checkin

### Agent request (plaintext example)

Outer UUID = **payloadUUID** on first message; inner `uuid` also = payload UUID.

```json
{
  "action": "checkin",
  "uuid": "80844d19-9bfc-47f9-b9af-c6b9144c0fdc",
  "ips": ["172.16.1.1"],
  "os": "macOS 10.15",
  "user": "its-a-feature",
  "host": "spooky.local",
  "pid": 4444,
  "architecture": "x64",
  "domain": "test",
  "integrity_level": 2,
  "external_ip": "",
  "process_name": "/path/to/binary"
}
```

All fields except `action` and `uuid` are optional. `integrity_level`: 1–4 (Windows: low/medium/high/SYSTEM; Linux: rough user/sudo/root mapping).

### Mythic response

```json
{
  "action": "checkin",
  "id": "822bbf1b-bda0-4bce-a4d3-a6bdb11b8a5f",
  "status": "success"
}
```

Agent must switch outer UUID to the returned `id` (callbackUUID) for all future messages. Re-checkin updates existing callback metadata.

### staging_rsa (RSA EKE, step 1)

Agent → Mythic:

```json
{
  "action": "staging_rsa",
  "pub_key": "base64 of RSA public key (PEM or inner base64 block)",
  "session_id": "20 char unique string"
}
```

Mythic → Agent:

```json
{
  "action": "staging_rsa",
  "uuid": "temp-staging-uuid",
  "session_key": "base64(RSA_encrypt(new_aes_session_key))",
  "session_id": "same 20 char string"
}
```

Next checkin uses **tempUUID** as outer UUID and the new session key for encryption.

---

## get_tasking

### Agent request

```json
{
  "action": "get_tasking",
  "tasking_size": 1,
  "get_delegate_tasks": true,
  "delegates": [
    {"message": "<agentMessage>", "c2_profile": "tcp", "uuid": "linked-callback-uuid"}
  ]
}
```

| Field | Default | Notes |
|-------|---------|-------|
| `tasking_size` | 1 | Max tasks to return. `-1` = all pending tasks. |
| `get_delegate_tasks` | true | Also fetch tasks for P2P-linked callbacks. |
| `delegates` | optional | Forward nested agent messages through egress. |

### Mythic response

```json
{
  "action": "get_tasking",
  "tasks": [
    {
      "command": "shell",
      "parameters": "{\"command\":\"whoami\"}",
      "timestamp": 1578706611.324671,
      "id": "c34bab2e-462e-49ab-9800-fbedaf53ad15"
    }
  ],
  "delegates": []
}
```

**Critical**: `parameters` is a **JSON string**, not a nested object. The agent must parse it.

Example task parameters the agent receives after Go `TaskFunctionCreateTasking`:

| Command | `parameters` string |
|---------|---------------------|
| `shell` | `{"command":"whoami"}` |
| `sleep` | `{"interval":10,"jitter":4}` |
| `download` | `{"file":"report.txt","path":"/tmp"}` |
| `upload` | `{"file":"<mythic-file-uuid>","remote_path":"/tmp/payload.exe"}` |
| `load` | `{"commands":["shell","ls"]}` |

Parameter names come from the Go command's `CommandParameters` definition. `TaskFunctionCreateTasking` can transform args before they reach the agent; the agent always sees the final `parameters` string.

`get_tasking` responses may also include `socks`, `rpfwd`, `interactive`, `edges`, `alerts`, and `responses` (same keys as post_response).

---

## post_response

### Agent request (envelope)

```json
{
  "action": "post_response",
  "responses": [
    {
      "task_id": "c34bab2e-462e-49ab-9800-fbedaf53ad15",
      "...": "per-task response fields (see below)"
    }
  ],
  "delegates": []
}
```

Each element in `responses` **must** include `task_id`. Additional keys depend on what the command reports.

### Mythic response

```json
{
  "action": "post_response",
  "responses": [
    {
      "task_id": "c34bab2e-462e-49ab-9800-fbedaf53ad15",
      "status": "success"
    }
  ],
  "delegates": []
}
```

On error: `"status": "error"`, `"error": "message"`. If Mythic can't deserialize the agent's response, the returned `responses` array may be **empty** — do not assume 1:1 echo.

Use `process_response` instead of `user_output` when the Go container's `TaskFunctionProcessResponse` should handle structured data via MythicRPC.

---

## Response formats by command type

All examples below are single entries inside the `responses` array of a `post_response` (or inline in `get_tasking`).

### Basic output (shell, sleep, cd, etc.)

```json
{
  "task_id": "uuid",
  "user_output": "DESKTOP\\bob",
  "completed": true,
  "status": "success"
}
```

| Field | Notes |
|-------|-------|
| `user_output` | Shown directly to operator. No further processing. |
| `completed` | `true` = task done; agent won't pick it up again. |
| `status` | `"success"` or any string. Prefix `"error: "` renders red in UI. |
| `process_response` | Raw bytes/string for Go `TaskFunctionProcessResponse` instead of direct display. |

Error with verbose output:

```json
{
  "task_id": "uuid",
  "completed": true,
  "status": "error: auth failed",
  "user_output": "Detailed error text shown in task body"
}
```

In-progress task:

```json
{
  "task_id": "uuid",
  "completed": false,
  "user_output": "working..."
}
```

---

### File download (agent → Mythic)

**Step 1 — register file**

```json
{
  "task_id": "uuid",
  "download": {
    "total_chunks": 4,
    "chunk_size": 512000,
    "full_path": "C:\\Users\\bob\\Desktop\\secret.txt",
    "filename": "secret.txt",
    "host": "ABC.COM",
    "is_screenshot": false
  }
}
```

Use `total_chunks: -1` if chunk count unknown; send actual count in a later chunk message.

**Mythic response**

```json
{
  "status": "success",
  "file_id": "new-file-uuid",
  "task_id": "uuid"
}
```

**Step 2+ — send chunks** (`chunk_num` is **1-based**)

```json
{
  "task_id": "uuid",
  "download": {
    "chunk_num": 1,
    "file_id": "file-uuid-from-step-1",
    "chunk_data": "base64_blob==",
    "chunk_size": 512000
  }
}
```

For chunk-only messages, set `total_chunks` to `null` in strongly typed agents to avoid registering a new file.

**Mythic chunk ack**

```json
{
  "status": "success",
  "task_id": "uuid"
}
```

---

### File upload (Mythic → agent)

Operator tasking arrives with a Mythic file UUID in `parameters`, not raw bytes:

```json
{"file": "mythic-file-uuid", "remote_path": "/tmp/tool.exe"}
```

Agent requests chunks from Mythic:

```json
{
  "task_id": "uuid",
  "upload": {
    "chunk_size": 512000,
    "file_id": "mythic-file-uuid",
    "chunk_num": 1,
    "full_path": "/tmp/tool.exe"
  }
}
```

`full_path` only needed if writing to disk. `chunk_num` is 1-based.

**Mythic response per chunk**

```json
{
  "status": "success",
  "total_chunks": 4,
  "chunk_num": 1,
  "chunk_data": "base64_of_data",
  "file_id": "mythic-file-uuid",
  "task_id": "uuid"
}
```

Repeat until all chunks received.

---

### Screenshot

Same as download with `is_screenshot: true`:

```json
{
  "task_id": "uuid",
  "download": {
    "total_chunks": 1,
    "host": "spooky.local",
    "filename": "screenshot 1",
    "is_screenshot": true
  }
}
```

Then send chunk(s) as in file download.

---

### File browser listing

**Tasking from UI** (arrives as JSON string in `parameters`):

```json
{
  "host": "ABC.COM",
  "path": "/Users/bob",
  "file": "Desktop",
  "full_path": "/Users/bob/Desktop"
}
```

**Agent response**

```json
{
  "task_id": "uuid",
  "user_output": "file browser listing",
  "file_browser": {
    "host": "ABC.COM",
    "is_file": false,
    "name": "Desktop",
    "parent_path": "/Users/bob",
    "success": true,
    "permissions": {"posix": "drwxr-xr-x"},
    "access_time": 1578706611324,
    "modify_time": 1578706611324,
    "size": 4096,
    "set_as_user_output": true,
    "files": [
      {
        "is_file": true,
        "name": "notes.txt",
        "permissions": {"posix": "-rw-r--r--"},
        "access_time": 1578706611324,
        "modify_time": 1578706611324,
        "size": 1234
      }
    ]
  }
}
```

List only immediate children — no recursion. Omit `host` for same-host callbacks. Root listing: `parent_path` = `""` or null.

---

### Process list

```json
{
  "task_id": "uuid",
  "processes": [
    {
      "process_id": 12345,
      "name": "evil.exe",
      "host": "ABC.COM",
      "parent_process_id": 1234,
      "architecture": "x64",
      "bin_path": "C:\\Users\\bob\\evil.exe",
      "user": "bob",
      "command_line": "evil.exe -f test.txt",
      "integrity_level": 3,
      "start_time": 1578706611324,
      "description": "not malware",
      "signer": "Bob's Software Co",
      "update_deleted": false
    }
  ]
}
```

`update_deleted: true` marks processes not in this array as deleted. Extra fields stored in metadata. Process browser inject/kill/token buttons pass: `{"host":"ABC.COM","process_id":1234,"architecture":"x64"}`.

---

### Credentials

```json
{
  "task_id": "uuid",
  "user_output": "dumped creds",
  "credentials": [
    {
      "credential_type": "plaintext",
      "realm": "SPOOKY.LOCAL",
      "credential": "SuperS3Cr37",
      "account": "itsafeature",
      "comment": "optional context"
    }
  ]
}
```

`credential_type` must be one of: `plaintext`, `certificate`, `hash`, `key`, `ticket`, `cookie`.

---

### Artifacts

```json
{
  "task_id": "uuid",
  "artifacts": [
    {
      "base_artifact": "Process Create",
      "artifact": "sh -c whoami",
      "needs_cleanup": false,
      "resolved": false
    },
    {
      "base_artifact": "File Write",
      "artifact": "/users/bob/Desktop/tool.exe",
      "needs_cleanup": true,
      "resolved": false
    }
  ]
}
```

---

### Add / remove commands

```json
{
  "task_id": "uuid",
  "user_output": "loaded new commands",
  "commands": [
    {"action": "add", "cmd": "shell"},
    {"action": "remove", "cmd": "sleep"}
  ]
}
```

Only registers commands Mythic already knows about (defined in Go container). Cannot register brand-new commands at runtime.

---

### Keylog

```json
{
  "task_id": "uuid",
  "keylogs": [
    {
      "user": "its-a-feature",
      "window_title": "Notepad - Untitled",
      "keystrokes": "typed text here"
    }
  ]
}
```

Empty `user` or `window_title` becomes `"UNKNOWN"`.

---

### P2P edges

Can appear inside `responses` or at top level of message:

```json
{
  "task_id": "uuid",
  "edges": [
    {
      "source": "egress-callback-uuid",
      "destination": "p2p-callback-uuid",
      "metadata": "{\"pipe\":\"\\\\.\\pipe\\abc\"}",
      "action": "add",
      "c2_profile": "smb"
    }
  ]
}
```

`action`: `"add"` or `"remove"`. Mythic auto-adds edges when `delegates` are forwarded.

---

### P2P delegates (nested messages)

In any action message:

```json
{
  "action": "get_tasking",
  "tasking_size": -1,
  "delegates": [
    {
      "message": "<full agentMessage for linked agent>",
      "c2_profile": "tcp",
      "uuid": "linked-callback-uuid"
    }
  ]
}
```

Each `message` is a complete envelope (UUID + encrypted JSON) for the linked agent.

---

## Container-side vs agent-side JSON

| Layer | Format | Who handles |
|-------|--------|-------------|
| Go `TaskFunctionCreateTasking` | Go structs / `taskData.Args` | Container transforms operator input → agent `parameters` string |
| Agent `get_tasking` task | `{"command":"...", "parameters":"{...}", "id":"..."}` | Agent parses `parameters` JSON string |
| Agent `post_response` | Hook keys above | Agent sends; Mythic processes; Go `TaskFunctionProcessResponse` optional |
| Go `TaskFunctionProcessResponse` | Receives `process_response` field bytes | Container registers files/creds via MythicRPC |

When implementing a new Go command, define both:
1. **Tasking JSON** the agent will receive in `parameters`
2. **Response JSON** the agent must send in `post_response.responses[]`

Match field names to the Go command's `CommandParameters` and to the hooking feature docs.

---

## Quick validation checklist

```
- [ ] Outer message: base64(UUID + encrypted JSON)
- [ ] Correct UUID phase (payload / temp / callback)
- [ ] get_tasking: parameters is a JSON string, not nested object
- [ ] post_response: every entry has task_id
- [ ] File chunks: chunk_num starts at 1
- [ ] Download register before chunks; use file_id from Mythic response
- [ ] Upload: agent pulls chunks via upload key, not inline in tasking
- [ ] completed/status set appropriately for long-running tasks
```

Full hooking features index: https://docs.mythic-c2.net/customizing/hooking-features
