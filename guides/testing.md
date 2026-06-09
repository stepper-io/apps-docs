---
title: Testing apps
slug: guides/testing
summary: Run an app against the Stepper test surface — push, connect, invoke, inspect.
category: testing
---

# Testing apps

> **Prerequisite:** install the CLI and log in first — see
> [Getting started](./getting-started.md).

While iterating, you push your bundle to Stepper as a non-live "test"
version and invoke actions / triggers against it without attaching them
to a workflow. There are two ways to drive that test surface:

- **The CLI** — `stpr-apps` (`stpr-apps push`, `stpr-apps dev test action <id>`,
  `stpr-apps dev logs`, etc.).
- **The MCP server bundled with the CLI** — same operations exposed as
  `apps_*` tools (`apps_push`, `apps_test_run`, `apps_test_status`,
  etc.) for editor agents.

Every step below shows both — pick whichever fits how you're working.

The `apps_*` MCP tools are self-describing: your MCP client hands the
agent each tool's parameter schema at call time, so the examples below
show the call *shape*, not an exhaustive parameter list. For the full
flag set on any CLI command, run `stpr-apps <cmd> --help` — it's always
matched to your installed version.

## The build loop

Build an app by iterating on a single **draft** version. A version stays in
draft until you promote it; while it's a draft you keep pushing under the
**same** `version` number and the test surface always serves your latest
bundle. The loop:

1. **Implement** part of the app (an action or trigger).
2. **Push** the bundle (`apps_push` / `stpr-apps push`) — same `version`.
3. **Connect** — create a test connection (bearer pairing or env-var
   reference), or create an OAuth2 connection in the Stepper UI.
4. **Test** the action / trigger against the connection.
5. **Inspect** the result; on error, read `execution.logs` (pull recent
   executions with `apps_test_tail_logs` / `stpr-apps dev logs`).
6. **Iterate** on the code, **push again under the same version**, and
   repeat from step 4.
7. When the version is ready, **promote** it (`apps_promote` /
   `stpr-apps promote`). The promoted version is the one workflows use —
   see [Publishing](./publishing.md).

**Do not bump `version` while iterating on a draft.** Bumping starts a brand
new version — you only do that to ship a **breaking change** to a version
that is already live. (Pushing the number that is currently live is blocked
with `LIVE_VERSION_OVERWRITE` precisely so a draft bump is a deliberate act.)

## Setup

### 1. Push the bundle

**MCP:**

```
apps_push
```

**CLI:**

```sh
stpr-apps push
```

Uploads the bundle for whichever `version` is declared in `src/index.ts`.
Push again after every code change **under the same version number** while
that version is a draft — the test surface always reads the most recently
pushed bundle. Don't bump the version to iterate (see
[the build loop](#the-build-loop)).

### 2. Create a test connection

#### Bearer auth — pairing handoff (MCP only)

The pairing-handoff flow is MCP-only: it exists so the secret value
(`api_key`, etc.) **never travels through the MCP channel** — your MCP
host may persist every frame (transcripts, cloud sync, screen
recordings).

```
apps_test_connection
  action: "start_bearer_pairing"
  name: "Prod"
```

Returns:

```json
{
  "pending_id": "pending_…",
  "pairing_url": "http://127.0.0.1:54213/connect/<nonce>",
  "expires_in": 300
}
```

Tell the user _"Open `pairing_url` in your browser and paste your API
key into the form."_ The page is served from a single-use localhost
listener and shuts down on submit. Then poll:

```
apps_test_connection
  action: "get_pairing_status"
  pending_id: "<from start_bearer_pairing>"
```

every couple of seconds until `status` is `ready`. The response then
includes `connection.id`.

#### Bearer auth — env-var or file reference

Skip the browser step when the key is already in an env var or file.

**MCP:**

```jsonc
{
  "name": "Prod",
  "fields_from": { "api_key": "env:STRIPE_LIVE_KEY" },
}
```

**CLI:**

```sh
stpr-apps dev connections create --name Prod --from api_key=env:STRIPE_LIVE_KEY
```

Supported schemes: `env:NAME` (must be set in the process that launched
the MCP server / CLI) and `file:/abs/path` (must be owner-only readable,
mode `0600` or stricter on POSIX). Anything else is rejected with
`SECRET_IN_TOOL_ARGS`.

The CLI also offers an interactive prompt:

```sh
stpr-apps dev connections create --name Prod
```

It asks for each auth field at the terminal — values are not written to
your shell history.

#### List existing connections

**MCP:**

```
apps_test_connection
  action: "list"
```

**CLI:**

```sh
stpr-apps dev connections list
```

#### OAuth2 auth

OAuth2 test connections cannot be created via the CLI / MCP — the OAuth
flow requires a browser. Create them through the Stepper UI. Once
created, they show up in the listings above.

### 3. Confirm the version is healthy

**MCP:**

```
apps_test_status
```

**CLI:**

```sh
stpr-apps dev status
```

Shows the bundle hash, env var count, and connection count.

### Set an environment variable

Apps read configuration from `context.env` (see
[reference/context](../reference/context.md#contextenv)). Set values
with `apps_set_env` (MCP) or the `stpr-apps env` subcommands (CLI) —
they **cannot** be set in the Stepper UI.

**MCP:**

```
apps_set_env
  entries: { AWS_REGION: "us-east-1" }
```

**CLI:**

```sh
stpr-apps env set AWS_REGION=us-east-1
stpr-apps env put STRIPE_LIVE_KEY        # masked prompt for secrets
```

The variable is then available as `context.env.AWS_REGION` in every
handler. Full reference (file/stdin upload, listing, removing,
per-version overrides):
[guides/environment-variables](./environment-variables.md).

## Testing an action

### Inspect parameters

**MCP:**

```
apps_test_parameters
  target: "action"
  mode: "schema"
  id: "create_contact"
  connectionId: "<id>"
```

**CLI:**

```sh
stpr-apps dev params action create_contact --connection <id>
```

Returns the parameter schema (fields, types, required, dependencies). If
any field is a dynamic dropdown, materialise its options:

**MCP:**

```
apps_test_parameters
  target: "action"
  mode: "options"
  id: "create_contact"
  parameterKey: "board"
  connectionId: "<id>"
```

**CLI:**

```sh
stpr-apps dev options action create_contact board --connection <id>
```

This runs the option getter end-to-end — the fastest way to catch shape
errors (missing `id`/`label`), 404s on dependent dropdowns, and empty
results.

### Invoke

**MCP:**

```
apps_test_run
  target: "action"
  id: "create_contact"
  connectionId: "<id>"
  input: { name: "Test Contact", email: "test@example.com" }
```

**CLI:**

```sh
stpr-apps dev test action create_contact \
  --connection <id> \
  --input '{"name":"Test Contact","email":"test@example.com"}'
```

The CLI has additional flags for larger payloads and interactive
prompting — see `stpr-apps dev test --help`.

**Pass plain scalar values — never typed wrapper objects:**

```jsonc
// WRONG
{ "input": { "board": { "type": "option", "refs": [], "value": { "id": "board_123" } } } }

// CORRECT
{ "input": { "board": "board_123" } }
```

### Read the execution summary

Both surfaces return an `execution` object with `status`, `data`,
`logs[]`, `error?`, and timing. The `logs[]` array contains the HTTP
requests your action made and any runtime exceptions — read it first
when diagnosing failures.

## Testing a trigger

### Polling triggers

Inspect the schema, then load samples.

**MCP:**

```
apps_test_parameters
  target: "trigger"
  mode: "schema"
  id: "new_contact"
  connectionId: "<id>"

apps_test_run
  target: "trigger_samples"
  id: "new_contact"
  connectionId: "<id>"
  input: { status: "active" }
```

**CLI:**

```sh
stpr-apps dev params trigger new_contact --connection <id>

stpr-apps dev test trigger new_contact \
  --connection <id> \
  --input '{"status":"active"}'
```

Returns an array of items shaped as `{ id, label, value }`. Empty results
are not failures — the API may simply have no matching data.

### Webhook triggers

The webhook subscribe / event playback / unsubscribe path is not yet
exposed via either surface. While you build a webhook trigger:

- Validate the shape of your sample / `exampleItem` data with the same
  `dev test trigger` / `apps_test_run { target: "trigger_samples" }`
  call shown above — it runs the `poll.invoke` path.
- End-to-end subscribe → event → handleWebhook → unsubscribe testing
  happens in the Stepper UI.

### Async actions

Async actions can be invoked the same way as regular actions but the
test surface does not yet wait for the callback to arrive. The execution
returns immediately with the expiry metadata; the action enters a
"pending callback" state. To validate the callback path end-to-end,
attach the action to a workflow in the UI and trigger it there.

## Tail recent executions

**MCP:**

```
apps_test_tail_logs
  tail: 5
```

**CLI:**

```sh
stpr-apps dev logs --tail 5
```

Useful for retrospective debugging. Flags to narrow and summarise the
results are listed under `stpr-apps dev logs --help`.

## Diagnosing failures

For most failures the execution log in the response is enough.

| Error category   | What to check                                                                 |
| ---------------- | ----------------------------------------------------------------------------- |
| 401 Unauthorized | `makeRequestHeaders` in `src/api.ts` — wrong header name / token wiring       |
| 403 Forbidden    | Token scopes — usually not a code fix                                         |
| 404 Not Found    | `BASE_URL`, path segments, missing API version                                |
| 400 Bad Request  | Request body field names, casing, JSON vs form-encoded                        |
| 422 Validation   | Missing required field; wrong enum value; wrong field type                    |
| 429 Rate Limit   | Wait and retry                                                                |
| 500 Server Error | Often a malformed request body; compare structure carefully with the API spec |

### Option getter shape errors

If the options call returns entries where `id` or `label` is
`undefined`, the option getter's `.map()` is reading the wrong property
from the API response. Common shape: the getter does `{ id: item }`
instead of `{ id: item.id }`. Re-read the API response shape (from the
execution logs) and fix the `.map()`.

### Dependent dropdown 404 ("undefined" in URL)

If the URL contains the literal string `undefined` (e.g.
`/boards/undefined/lists`), the option getter is missing its
guard-against-undefined for the dependency value:

```typescript
import type { Context, PaginatedResponse } from '@stepper-io/core';

export const getLists = async (
  context: Context,
  boardId?: string,
): Promise<PaginatedResponse> => {
  if (!boardId) {
    return { items: [], hasMore: false, nextCursor: null };
  }
  // …
};
```

### Runtime exceptions

Uncaught errors in your `invoke` / `poll` function show up in
`execution.error` and `execution.logs`. The stack trace points to the
file and line.

## Diagnosis strategy

1. **Read `execution.logs`** — shows actual HTTP request URL, response
   status, response body, and stack traces.
2. **Categorise** the error (auth / endpoint / body / response-shape /
   option-getter).
3. **Read the source file** that's failing.
4. **Read the API docs** for the correct endpoint and request format.
5. **Apply the smallest fix** that addresses the root cause.
6. **Re-push** and re-invoke.

Don't make speculative changes — each fix should target a specific,
identified cause.

## Tips

- Push after every code change before testing, keeping the same `version`
  while the version is a draft; the test surface always reads from the most
  recently pushed bundle. Bump the version only for a breaking change to a
  live version.
- For 400 errors, the response body usually tells you which field is
  wrong or missing.
- For 404s, check both `BASE_URL` and the path segment in your
  `client.get/post/etc` call.
- Empty trigger results are NOT failures; the API may just have no data.
