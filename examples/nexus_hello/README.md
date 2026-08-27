# Nexus-hello agent

Demonstrates `nexus_mcp_gateway(agent_id)`: one call in `Agent(mcp_servers=[...])`
exposes everything registered for this agent — a mix of native Nexus services (called
directly) and 3rd-party servers (proxied through the Durable Tools Gateway) — as one bag
of tools. Resolved fresh from the gateway on every turn; nothing is cached in the
workflow.

Registration is a separate, one-shot step — the workflow only *looks up* what's
registered, never registers anything itself. Both steps are plain `temporal workflow
signal` calls, no SDK code. Tool lists are never cached: they're fetched live, from the
real MCP server, on every `list_tools()` call.

Tools (registered under `agent_id="nexus-hello"`):
- `demo_get_fun_fact` - a 3rd-party (non-Nexus) MCP server, reached through the
  **Durable Tools Gateway** ("demo" -> `http://127.0.0.1:8765/mcp`).
- `demo-nexus_get_lucky_number` - a **Nexus-native** MCP server, called directly - no
  gateway hop.

## How it works

**0. Discovery, once per turn.** `list_tools()` calls
`RegistryService.list_agent_entries("nexus-hello")`, which returns native
`(name, endpoint)` pairs plus live-fetched 3rd-party tool dicts. Nothing is cached.
Native vs. remote is tracked explicitly from this response, never inferred from the
tool's own name.

```
Discovery -- once per turn, before any tool call

┌───────┐
│ Agent │
└───┬───┘
    │  Nexus: RegistryService.ListAgentEntries("nexus-hello")
    ▼
┌───────────────────────────┐
│  Nexus Operation Handler  │   "Durable Tools Gateway" --
│  (durable_tools_gateway)  │   returns {native_servers, remote_tools}
└───────────────────────────┘
```

Three ways to reach an MCP server. This demo uses the first two, both driven off that
one discovery call.

**1. Nexus-native tool** (`demo-nexus_get_lucky_number`). The tool server IS a Nexus
operation handler. No gateway, no activity. Discovery (step 0) only hands back its
`(name, endpoint)` -- the agent still calls it directly for both its tool list and the
call itself, one Nexus hop each.

```
Nexus-native tool -- demo-nexus_get_lucky_number
("MCPServerStdio"-shaped, but the transport is Nexus, not a process or HTTP)

┌───────┐
│ Agent │
└───┬───┘
    │  Nexus: demo-nexus.ListTools
    │  Nexus: demo-nexus.GetLuckyNumber(topic)
    ▼
┌───────────────────────────┐
│  Nexus Operation Handler  │
│  (nexus_tool_service.py)  │
└───────────────────────────┘
```

**2. Gateway-proxied tool** (`demo_get_fun_fact`). The real MCP server only speaks HTTP.
The gateway holds the URL and dispatches for it, so the agent never has to.
`just register-third-party` (`temporal workflow signal`, same shape as
`register-native`) only validates the URL — the actual tool list is fetched live at
discovery time, every turn, as a standalone activity (Nexus + SAA). Needs the dynamic
config `just temporal` sets: `nexusoperation.enableStandalone`/`activity.enableStandalone`.

```
Gateway-proxied tool -- demo_get_fun_fact

┌───────┐
│ Agent │
└───┬───┘
    │  Nexus: RegistryService.CallTool(agent_id, alias, name, args)
    ▼
┌───────────────────────────┐
│  Nexus Operation Handler  │   "Durable Tools Gateway" --
│  (durable_tools_gateway)  │   isolates auth/creds from the agent
└─────────────┬─────────────┘
              │  standalone activity: mcp_proxy_activity
              │  (Nexus + SAA -- no backing per-call workflow)
              ▼
       ┌──────────────────┐
       │    MCP server    │
       │  tool_server.py  │   HTTP
       └──────────────────┘
```

**3. Traditional MCP with Temporal plugin** (not used by this demo — shown for contrast). HTTP wrapped in activities.
This is what `stateless_mcp_server`/`MCPServerStreamableHttp` give you.

```
Traditional MCP -- for contrast, not used by this demo

┌───────┐
│ Agent │
└───┬───┘
    │  HTTP (wrapped in activity): ListTools()
    │  HTTP (wrapped in activity): CallTool(name, args)
    ▼
┌────────────────────────────┐
│         MCP server         │
│  served at http://.../mcp  │
└────────────────────────────┘
```

Three Temporal namespaces to demonstrate cross-namespace Nexus calls:

| Namespace | Hosts |
|---|---|
| `default` | The agent (`worker.py`), session-manager, FastAPI/UI. |
| `gateway` | The Durable Tools Gateway. |
| `nexus-mcp-server` | The demo Nexus-native tool service. |

## Layout

| File | Role |
|---|---|
| `workflow.py` | `NexusHelloAgentWorkflow` - one `ask` handler, `mcp_servers=[nexus_mcp_gateway(AGENT_ID)]`. |
| `worker.py` | Worker on `default`. No Nexus-related plugin config. |
| `tool_server.py` | Demo 3rd-party MCP server (`get_fun_fact`). |
| `nexus_tool_service.py` | Demo Nexus-native MCP server (`get_lucky_number`), built on `authoring.MCPOverNexusServiceHandler`. |

## Run it

Prereqs:
- From the repo root, `cp .env.example .env.local` and set `OPENAI_API_KEY`.
- `nexus-mcp` extra needs Python >=3.13 (`uv sync --extra nexus-mcp`, or just `uv sync` on 3.13+).
- `temporal` CLI on PATH (the stable public release; no custom build needed).

Each in its own terminal, in order:

```sh
just temporal             # 1. local Temporal dev server
just setup-nexus          # 2. ONE-SHOT: 3 namespaces + 2 Nexus endpoints
just tool-server          # 3. demo 3rd-party MCP tool server
just registry             # 4. durable tools gateway (no seed config -- starts empty)
just nexus-tool-service   # 5. demo Nexus-native tool service
just register-native      # 6. ONE-SHOT: tags demo-nexus under agent_id "nexus-hello"
just register-third-party # 7. ONE-SHOT: tags demo under agent_id "nexus-hello"
just session-manager      # 8. session-manager worker
just server               # 9. builds UI, serves API + UI on :8000
just worker               # 10. this agent's worker
```

Open http://localhost:8000, pick **Nexus Hello**, start a chat. Both tools work
immediately.

```
(every turn)                 default -> RegistryService.list_agent_entries("nexus-hello")
demo_get_fun_fact:           default -> RegistryService (gateway) -> mcp_proxy_activity (standalone activity) -> tool_server.py (HTTP)
demo-nexus_get_lucky_number: default -> nexus_tool_service.py (nexus-mcp-server namespace)
```

Without `just` (from the repo root):

```sh
uv run --extra nexus-mcp python -m examples.nexus_hello.tool_server
TEMPORAL_NAMESPACE=gateway uv run --extra nexus-mcp --group examples python -m durable_tools_gateway.worker
TEMPORAL_NAMESPACE=nexus-mcp-server uv run --extra nexus-mcp python -m examples.nexus_hello.nexus_tool_service
temporal workflow signal --namespace gateway --workflow-id mcp-tool-registry --name register_native \
    --input '"nexus-hello"' --input '"demo-nexus"' --input '"nexus-hello-demo-endpoint"'
temporal workflow signal --namespace gateway --workflow-id mcp-tool-registry --name register_external \
    --input '"nexus-hello"' --input '"demo"' --input '"http://127.0.0.1:8765/mcp"'
uv run --group examples python -m examples.session_manager_worker
uv run --group examples python -m examples.app examples/nexus_hello/agents.toml --host 0.0.0.0 --port 8000
uv run --extra nexus-mcp --group examples python -m examples.nexus_hello.worker
```

(`just setup-nexus`'s namespace/endpoint creation is one-shot infra setup - see the justfile
for the raw `temporal operator ...` commands if running without `just`.)

## If the UI doesn't show "Nexus Hello"

The web UI's `SessionManagerWorkflow` is a singleton set once from whichever `agents.toml`
first started it - restarting `just server` doesn't refresh it. Terminate and let a fresh one
start:

```sh
temporal workflow terminate --workflow-id session-manager
```
