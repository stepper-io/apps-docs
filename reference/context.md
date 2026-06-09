---
title: Context Reference
slug: reference/context
summary: The Context object passed into every handler — input, auth, env, api, logger.
category: reference
---

# Context Reference

Every handler — `authentication.test`, `action.call.invoke`,
`trigger.poll.invoke`, `trigger.handleWebhook`, option getters,
`label` functions, `cost` functions, `describe` functions — receives a
single `Context` argument.

```typescript
import type { Context, Input } from '@stepper-io/core';

export type Context<TInput extends Input = Input> = {
  input: TInput;
  env: any;
  auth: any;
  app: StepperApp;
  api: API;
  logger?: Logger;
  metadata?: ContextMetadata;
};
```

## `context.input`

Field values the user supplied, keyed by field `key`. For triggers
backed by webhooks, also contains `webhookPayload`. For list actions and
option getters, may also contain `nextCursor` and `search`.

```typescript
const name: string = context.input.name;
const cursor: string | undefined = context.input.nextCursor;
```

Scalar values arrive natively typed — `number`/`integer` as JS numbers,
`boolean` as a boolean, `datetime` as an ISO 8601 string, and
`string`/`text`/`password` as strings. Dropdown values come through as
raw IDs (the option's `id`), not the full `DropdownOption` object. See
[reference/fields](./fields.md#scalar-primitives) for the full table.

## `context.auth`

Credentials Stepper has for this connection. Populated from the
authentication block's `fields` plus the OAuth2 token data and any
`storeTestResult` payload. Common shapes:

```typescript
// Bearer
const apiKey: string = context.auth.api_key;

// OAuth2
const accessToken: string = context.auth.access_token;
```

For OAuth2, `access_token` is auto-refreshed before your handler runs.

## `context.env`

Your app's environment variables. Set via the `apps_set_env` MCP tool or
the `stpr-apps env` CLI subcommands (not the Stepper UI); available to
all handlers in the app. Values are always strings — coerce as needed.

```typescript
const region: string = context.env.AWS_REGION;
const port = Number(context.env.PORT);
```

See [guides/environment-variables](../guides/environment-variables.md)
for setting, listing, and removing values.

## `context.app`

The current `StepperApp` object. Mostly useful when you want to read
`context.app.version` or iterate over `context.app.actions`.

## `context.metadata`

```typescript
interface ContextMetadata {
  invocationId?: string;
  runId?: string;
  workflowId?: string;
  [key: string]: any;
}
```

Identifiers for the current execution — useful for logging correlation
or idempotency keys.

## `context.logger`

```typescript
export interface Logger {
  debug(message: string, data?: unknown): void;
  info(message: string, data?: unknown): void;
  warn(message: string, data?: unknown): void;
  error(message: string, data?: unknown): void;
}
```

Captured logger entries are returned with the invocation response in the
test surface, and persisted to per-version test logs for non-live
versions. Live runs receive a no-op logger — `ctx.logger?.info(...)` is
always safe.

```typescript
context.logger?.info('starting sync', { since: context.input.nextCursor });
```

## `context.api`

A helper bundle scoped to this invocation. Holds an HTTP client, a
key/value store, callback URLs, file storage, error reporting, and
event subscription.

```typescript
import type { API } from '@stepper-io/core';

export type API = {
  request: RequestClient;
  get: RequestClient;
  post: RequestClient;
  patch: RequestClient;
  put: RequestClient;
  delete: RequestClient;
  callbackUrl: () => Promise<string>;
  notificationUrl: () => Promise<{ success: string; failure: string }>;
  storeTemporaryFile: (file: TemporaryFile) => Promise<string>;
  log: (message: string) => void;
  hash: (
    input: string,
    algorithm: 'sha256' | 'sha512' | 'md5',
  ) => Promise<string>;
  JSON: { parse: (s: string) => any; stringify: (v: any) => string };
  kv: {
    get: (key: string) => Promise<string | null>;
    set: (
      key: string,
      value: string,
      options?: { ttl?: number },
    ) => Promise<void>;
    delete: (key: string) => Promise<void>;
  };
  error: {
    unknown: (message: string, details?: unknown) => void;
    notFound: (message: string, details?: unknown) => void;
    nonRetryable: (message: string, details?: unknown) => void;
    rateLimitHit: (
      message: string,
      retryAfter?: number | Date,
      details?: unknown,
    ) => void;
    staleAuthentication: (message: string, details?: unknown) => void;
    criticalAuthentication: (message: string, details?: unknown) => void;
  };
  resolveURLParameters: (value: string) => string;
};
```

### HTTP client

`request`, `get`, `post`, `patch`, `put`, `delete` all share the same
signature: `(url, options?) => Promise<Response>`. Use them (or wrap
them in an `appClient` helper — see
[guides/api-client-manual](../guides/api-client-manual.md)) for all
outbound HTTP. Calls go through Stepper's logging and rate-limit
infrastructure; raw `fetch` bypasses it.

### `callbackUrl()` and `notificationUrl()`

Return URLs the platform can post back to, used by async actions and
some webhook subscribe flows.

- `callbackUrl()` — a single URL.
- `notificationUrl()` — `{ success, failure }` pair for async actions.

See [guides/actions-async](../guides/actions-async.md).

### `storeTemporaryFile(file)`

Upload a file to Stepper's temporary file store and get back a URL
usable in downstream steps. Accepts base64 or remote URL sources:

```typescript
import type { TemporaryFile } from '@stepper-io/core';

const file: TemporaryFile = {
  type: 'base64',
  fileName: 'attachment.pdf',
  mimeType: 'application/pdf',
  base64: '…',
};
const url = await context.api.storeTemporaryFile(file);

const remote: TemporaryFile = {
  type: 'url',
  url: 'https://example.com/file.pdf',
  fileName: 'file.pdf',
};
const url2 = await context.api.storeTemporaryFile(remote);
```

### `hash(input, algorithm)`

Cryptographic hash helper — handy for verifying HMAC webhook
signatures.

```typescript
const sig = await context.api.hash(rawBody, 'sha256');
```

### `kv`

Per-app key/value store. Use for caching short-lived values (rate-limit
tokens, dedup keys, etc.). The optional `ttl` is seconds.

```typescript
await context.api.kv.set('last_sync', new Date().toISOString(), { ttl: 3600 });
const last = await context.api.kv.get('last_sync');
await context.api.kv.delete('last_sync');
```

### `error`

Call these instead of `throw new Error(...)` so the runtime classifies
the failure correctly (retry vs. fail; refresh credentials vs. surface
to the user).

| Method                           | Use when                                                                                             |
| -------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `unknown(msg)`                   | You don't know the cause. The runtime retries.                                                       |
| `notFound(msg)`                  | The resource does not exist (e.g. 404). Usually a user-facing problem.                               |
| `nonRetryable(msg)`              | The error is permanent (bad input, validation failure). Do not retry.                                |
| `rateLimitHit(msg, retryAfter?)` | Provider rate-limited the call. `retryAfter` may be seconds or a `Date`.                             |
| `staleAuthentication(msg)`       | The credentials need refresh (401 on OAuth2). Triggers a token refresh + retry.                      |
| `criticalAuthentication(msg)`    | Credentials are unrecoverable. The connection is flagged broken and the user is asked to re-connect. |

```typescript
if (response.status === 401) {
  context.api.error.staleAuthentication('Token rejected');
  return;
}
```

### Error classes (alternative)

You can also `throw` typed error subclasses — `UnknownError`,
`NotFoundError`, `NonRetryableError`, `RateLimitHitError`,
`StaleAuthenticationError`, `CriticalAuthenticationError`. They map to
the same runtime behaviour as the `api.error.*` helpers.

```typescript
import { NotFoundError } from '@stepper-io/core';

throw new NotFoundError('Contact not found', { id: context.input.contact_id });
```

## `Invoke<TResponse, TInput>`

The signature every handler conforms to:

```typescript
import type { Invoke, Input } from '@stepper-io/core';

const handler: Invoke<{ id: string }, { name: string }> = async (context) => {
  return { id: context.input.name };
};

export type InvokeSig<TResponse, TInput extends Input> = (
  context: Context<TInput>,
) => Promise<TResponse> | TResponse;
```

Use the generic form when you want strong typing on `context.input` and
the return value; the platform infers types from the field definitions
where it can.
