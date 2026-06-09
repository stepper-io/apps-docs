---
title: Environment variables
slug: guides/environment-variables
summary: Set per-app runtime config that handlers read from context.env. CLI or MCP only — not the Stepper UI.
category: configuration
---

# Environment variables

Per-app runtime configuration available to every handler as
`context.env.NAME`. Use them for things like region codes, base URL
overrides, feature flags, and secrets you don't want to bake into the
bundle.

> **Set them with the CLI or the MCP server — there is no UI for env
> vars.** Connections (and their auth fields) are managed in the Stepper
> UI; env vars are author-side config and live with the app's other CLI-
> managed state.

See [reference/context → `context.env`](../reference/context.md#contextenv)
for how handlers read them.

## Read in code

```typescript
import type { Context } from '@stepper-io/core';

export const invoke = async (context: Context) => {
  const region = context.env.AWS_REGION;
  const baseUrl = context.env.API_BASE_URL ?? 'https://api.example.com';
  // …
};
```

Values are always strings. Coerce numbers / booleans yourself.

## Set values

The `env set` family upserts — passing a key that already exists
overwrites it; existing keys you don't mention are left alone.

### Inline `KEY=VALUE` pairs

**MCP:**

```
apps_set_env
  entries: { AWS_REGION: "us-east-1", FEATURE_X: "1" }
```

**CLI:**

```sh
stpr-apps env set AWS_REGION=us-east-1 FEATURE_X=1
```

CLI must be run from inside the app directory (the key is detected from
`package.json#name`). To operate on a different app, `cd` into it.

### From a `.env` file

```sh
stpr-apps env set --file .env
```

Standard `.env` format: `KEY=VALUE` lines, blank lines and `#` comments
ignored. Entries with empty values (`KEY=`) are skipped, not treated as
deletions — use `env unset` to remove.

### From stdin (CI-friendly)

```sh
cat secrets.env | stpr-apps env set --stdin
```

Same `.env` format as `--file`. Useful when the values come from a CI
secret manager and you don't want to land them on disk.

### Masked TTY prompt (single secret)

```sh
stpr-apps env put STRIPE_LIVE_KEY
```

Prompts for the value with keystrokes masked — the secret never lands in
your shell history. Use this any time you'd otherwise type a sensitive
value on the command line.

## List values

**MCP:**

Returns from `apps_set_env` (masked values are in the response). To list
without setting, the MCP surface does not currently expose a read-only
list — use the CLI.

**CLI:**

```sh
stpr-apps env list                # masked
stpr-apps env list --unmask       # raw values
stpr-apps env list my-app         # another app (read-only positional)
```

`env list` is the only env subcommand that accepts a positional app key
override — set/put/unset always operate on the current directory's app
to avoid ambiguity.

## Remove values

**MCP:** pass `null` in the `entries` map:

```
apps_set_env
  entries: { FEATURE_X: null }
```

**CLI:**

```sh
stpr-apps env unset FEATURE_X
stpr-apps env unset FEATURE_X DEBUG_MODE      # multiple
stpr-apps env unset FEATURE_X --yes           # skip confirmation
```

The CLI confirms before deleting unless you pass `--yes`.

## Versioning

By default, env subcommands operate on the app and the value is
available across versions — you don't have to re-set after every push.
Pass `--ver <n>` (or `version` to MCP `apps_set_env`) to target a
specific version when you need a per-version override.

```sh
stpr-apps env set --ver 3 STAGING_FLAG=1
stpr-apps env list --ver 3
```

## Verify

After setting, confirm both at the platform and in code:

1. `stpr-apps env list` — confirm the value is stored.
2. `stpr-apps dev status` — `env_count` should reflect the totals.
3. Push, then invoke a handler that reads the var via
   [`stpr-apps dev test action`](./testing.md#invoke) and inspect the
   execution logs.

## Common mistakes

- **Forgetting that env vars are not in the bundle.** Setting a var
  doesn't require a re-push, but a fresh `push` doesn't carry local
  `.env` values up either — only `env set --file .env` does.
- **Expecting non-string values.** `context.env.PORT` is `"8080"`, not
  `8080`. Coerce with `Number(...)` / a string compare.
- **Pasting secrets via `env set KEY=...`.** The value lands in shell
  history. Use `env put KEY` (masked prompt) or `env set --file` /
  `--stdin` for anything sensitive.
- **Trying to set env vars in the Stepper UI.** There's no surface for
  it — env vars are author-side config, set by the developer building
  the app via this CLI / MCP.
