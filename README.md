# agent-backed-llm-server

> [!NOTE]
> **Preview only.** APIs and design are unstable and subject to change.

An OpenAI-compatible **LLM endpoint** backed by the Codex CLI running in
docker. It lets a subscription (`~/.codex` login, no API key) be
consumed through the standard `POST /v1/chat/completions` wire protocol.

It is the backend half of a split with
[`workflow-agent`](https://github.com/obeli-sk/workflow-agent):

```
FRONTEND  workflow-agent           THE AGENT (FFQN prefix: obelisk-agent)
  - pure HTTP, holds the conversation in durable workflow state
  - each turn: POST /v1/chat/completions with the FULL message history
             |
             |  standard, stateless-looking chat completions
             v
BACKEND   agent-backed-llm-server   THE ENDPOINT (this app)
  - webhook receives the request, a long-running workflow (one per conversation)
    owns the docker container + warm Codex CLI and answers the turn
```

The frontend reaches it through its LLM integration: `obelisknet-local serve` with
`OBELISKNET_LOCAL_LLM_BASE_URL` pointing at this app **or** straight at OpenRouter /
OpenAI / vLLM / Ollama. This app only exists so a Codex *subscription* (no
API key) can be spoken to over the same standard wire.

The gateway passes the client's system message to the CLI, alongside its tool
calling instructions. It does not add application-specific documentation.
For example, `workflow-agent` includes the Obelisk docs index in its own system
message; other clients can supply instructions for their own domain.

Idle expiry is transparent to subsequent requests: the gateway starts a fresh
session using the full supplied conversation, preserving tool calls and results.
Retries of deliberately stopped requests still report the stop; a later,
different input can start a new session.

See [DESIGN.md](DESIGN.md) for how the stateless wire is bridged onto a stateful,
durable CLI session (the stub pair, header-less pairing, idle teardown, tool calls).

## Ports

This app runs a **second** Obelisk instance next to [`workflow-agent`](https://github.com/obeli-sk/workflow-agent), so `server.toml`
shifts every port +100 off the defaults: API `5105`, Web UI `8180`, and the
internal HTTP server (which serves `/v1/chat/completions`) `9290`, since `9190` is the
LLM integration of `obelisknet-local` in front of it.

Model discovery and inference use `internal`, since inference spends LLM tokens.
`just serve` starts it with `--dev` for local access without credentials; keep
the listener on localhost. Hosted instances use platform authentication at
`https://internal--<app>.<domain>`. A frontend calling that endpoint needs an
accepted bearer token in `LLM_API_KEY`. The public `external` listener stays
closed. Choose an app name of at most 20 characters before deploying to Obelisk Cloud.

## Run

```sh
just build    # build docker.io/getobelisk/agent-backed-llm-server:latest
just rebuild  # refresh the base image and reinstall Codex without build cache

codex login  # authenticate once -> ~/.codex
             # AGENT_HOST_CODEX_DIR selects what gets mounted

# The webhooks call this server's API with its startup token (an internal
# secret in app.toml). `just serve` still presents
# OBELISK_API_TOKEN, which the server also accepts. `direnv` users get one from
# .envrc-example; otherwise export it before `just serve`:
export OBELISK_API_TOKEN=$(obelisk generate token)
export OBELISK_API_URL=http://127.0.0.1:5105
export INTERNAL_BASE_URL=http://127.0.0.1:9290

just serve    # start Obelisk, wait for its API, then submit model discovery
```

`server.toml` is the platform config (ports, database, webhook timeout, exec gate),
`app.toml` the app policy (`app_name`, public env, secrets, outbound HTTP, reviewed
exec digests), and `deployment.toml` the components. After editing an exec
activity, `just fix` appends its new digest in `app.toml` next to the old one:
drop the old digest and copy the new one into the `server.toml` exec gate.

## Model inventory

`just serve` runs `scripts/serve.sh`, which submits
`agent-backed-llm:models/workflow.refresh-model-inventory` after the authenticated
API is ready. Startup discovery probes Codex in a short-lived
container using the same image, auth mounts, default model, and extra arguments
as real sessions. Codex app-server's
`model/list` supplies the catalog; no inference prompt is sent.

The launch script calls `OBELISK_API_URL` with
`OBELISK_API_TOKEN` (default the repository folder name). It forwards termination
to Obelisk and waits up to `MODEL_DISCOVERY_STARTUP_TIMEOUT_SECONDS` (default 90)
for API readiness. Starting `obelisk server run` directly bypasses the startup
discovery. Discovery runs once per `just serve` invocation, with no periodic refresh.
Restart with `just serve` after rebuilding or changing the image to discover its catalog.
Set `OBELISK_API_URL` and `INTERNAL_BASE_URL` to the configured listener URLs.
The external launch/chat helpers require these shell variables; app components
receive their own API URL from the internal `api-url` source.

```sh
curl -fsS "$INTERNAL_BASE_URL/v1/models"    # read the persisted inventory
```

`GET /v1/models` returns an OpenAI-shaped list with explicit wire IDs such as
`codex/<discovered-model>`. Each entry includes its
display name, CLI capabilities, and discovery timestamp. The `backends` metadata
reports `ready`, `stale`, `unavailable`, or `pending`, the last attempt, and any
failure. A failed refresh preserves the last successful catalog for that
backend. With no successful discovery it returns HTTP 503; a cached inventory
returns HTTP 200. Results live in Obelisk's execution history, so normal execution
retention also controls how long cached catalogs survive.

Discovery lists CLI-supported models; it does not guarantee account entitlement
for every inference request. Unsupported models still produce typed errors.
Rebuild the image with `just build` before using discovery for the first time.

`workflow-agent` and `demo-agent` use this endpoint automatically when available.
To generate an explicit fallback `AGENT_MODELS` catalog for a client:

```sh
export AGENT_MODELS=$(curl -fsS "$INTERNAL_BASE_URL/v1/models" | jq '[.data[] |
  {id, label: .display_name, api_type: "openai-chat-completions", wire_model: .id}]')
```

Run the protocol, workflow, and launcher regression tests in the dev shell:

```sh
nix develop -c node --experimental-vm-modules --test agent-server/*.test.js src/workflow/*.test.cjs scripts/*.test.cjs
```

## Test

```sh
curl -i "$INTERNAL_BASE_URL/v1/chat/completions" \
  -H content-type:application/json -d '{
    "model": "codex",
    "messages": [{"role":"user","content":"Say hi in one word."}]
  }'
```

Or use the helper, which takes a prompt and an optional model (default `codex`):

```sh
just chat "Say hi in one word."
just chat "Say hi in one word." "codex/<model-from-v1/models>"
# equivalently: ./scripts/chat.sh "<prompt>" [model]
```

Successful responses include `x-obelisk-execution-id`, the backing session
workflow execution id to inspect with `obelisk execution status/events/result`.

Point the LLM integration of
[`workflow-agent`](https://github.com/obeli-sk/workflow-agent) (or any other app) at it with
`OBELISKNET_LOCAL_LLM_BASE_URL=http://127.0.0.1:9290/v1` for `obelisknet-local serve`; any OpenAI client
can also use that URL directly (the base URL includes the version path, as OpenAI SDKs expect).
All requests use Codex.

### Selecting the model per request

`model` selects a concrete CLI model as `codex/<model>`. Everything after the
first `/` is passed to `codex -m`. Without a `/`, `AGENT_CODEX_MODEL` applies if
set; otherwise Codex chooses its own default model using the mounted configuration.
Use `AGENT_CODEX_EXTRA_ARGS` for additional CLI arguments.

```sh
just chat "hi" "codex/<model-from-v1/models>"  # explicit discovered model
just chat "hi" codex                          # configured or CLI default model
```

The model is fixed when the session starts (turn 0). A warm session keeps its
model for the rest of the conversation; changing `model` mid-conversation re-pairs
to the existing session (pairing hashes the history, not the model) and is
ignored.
