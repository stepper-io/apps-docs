---
title: Authentication Reference
slug: reference/authentication
summary: Every authentication variant — bearer, oauth2, basic, custom, none.
category: reference
---

# Authentication Reference

The `authentication` block on `StepperApp` is one of five tagged
variants. They all share the same base.

```typescript
import type { Authentication } from '@stepper-io/core';

export type Authentication =
  | BearerAuthentication
  | OAuth2Authentication
  | BasicAuthentication
  | CustomAuthentication
  | NoneAuthentication;
```

## Shared base

Every variant carries these properties:

```typescript
import type { Invoke, Input } from '@stepper-io/core';

interface AuthenticationBase {
  test: Invoke<any, Input>;
  label?: string | Invoke<string, Input>;
  storeTestResult?: boolean;
}
```

- **`test`** — async function called when a user adds a connection. Its
  job is to verify the credentials work. Throw or call
  `context.api.error.staleAuthentication(...)` to reject. The returned
  value is discarded unless `storeTestResult` is `true`.
- **`label`** — string or function used to label the connection in the
  Stepper UI. Always include the app name. The function form receives
  `context.input` (the values from `authentication.fields`).
- **`storeTestResult`** — when `true`, the value `test` returns is
  merged into `context.auth` for subsequent actions/triggers. Use this
  to capture an account ID or workspace identifier discovered during
  the connection test.

## Bearer

```typescript
import type { BearerAuthentication } from '@stepper-io/core';

const auth: BearerAuthentication = {
  type: 'bearer',
  fields: [
    {
      key: 'api_key',
      type: 'password',
      required: true,
      label: 'API Key',
    },
  ],
  storeTestResult: true,
  label: (context) => `Acme (${context.auth.account_name ?? 'connected'})`,
  test: async (context) => {
    // call a /me endpoint; the returned value is merged into context.auth
    // (storeTestResult: true), so label can use a human-readable identifier
    // — never a token fragment.
  },
};
```

Use bearer when the API accepts a long-lived API key or token in a
header.

See [guides/authentication-bearer](../guides/authentication-bearer.md).

## OAuth2

```typescript
import type { OAuth2Authentication } from '@stepper-io/core';

const auth: OAuth2Authentication = {
  type: 'oauth2',
  oauth2: {
    authorizationUrl: 'https://app.example.com/oauth/authorize',
    accessTokenUrl: 'https://api.example.com/oauth/token',
    refreshAccessTokenUrl: 'https://api.example.com/oauth/token',
    scopes: ['read', 'write'],
    enablePkce: true,
    clientCredentialsIn: 'headers',
  },
  fields: [],
  test: async () => {
    // verify the access token
  },
};
```

OAuth2 sub-config:

| Property                | Type                                   | Notes                                                                                                                             |
| ----------------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `authorizationUrl`      | `string \| (ctx) => string`            | Authorization endpoint. Use the function form if it depends on a field like `subdomain`.                                          |
| `accessTokenUrl`        | `string \| (ctx) => string`            | Token-exchange endpoint.                                                                                                          |
| `refreshAccessTokenUrl` | `string \| (ctx) => string`            | Token-refresh endpoint. Usually the same as `accessTokenUrl`.                                                                     |
| `scopes`                | `string[]`                             | Scopes requested during the authorization step.                                                                                   |
| `enablePkce`            | `boolean`                              | Use PKCE for the authorization-code flow. Recommended whenever the provider supports it.                                          |
| `clientCredentialsIn`   | `'headers' \| 'body' \| 'both'`        | Where to send the client ID/secret on the token request. Defaults to `both`. Some providers (Kit is one) reject `both` with "more than one mechanism for authenticating the client", so set `body` or `headers` to match the provider's docs. |
| `detectOAuth2Error`     | `(response, errorText) => {…} \| null` | Hook for providers that don't follow RFC 6749 error shapes. Return a normalised `{ isOAuth2Error, errorType, errorDescription }`. |

`context.auth.access_token` is automatically populated. Refresh is
handled by the runtime — your job is to provide the URLs and scopes.

See [guides/authentication-oauth2](../guides/authentication-oauth2.md).

## Basic

```typescript
import type { BasicAuthentication } from '@stepper-io/core';

const auth: BasicAuthentication = {
  type: 'basic',
  fields: [
    { key: 'username', type: 'string', required: true, label: 'Username' },
    { key: 'password', type: 'password', required: true, label: 'Password' },
  ],
  test: async (context) => {
    // verify with HTTP Basic against a /me endpoint
  },
};
```

Use for APIs that use HTTP Basic auth. The runtime does _not_ set the
`Authorization` header for you — build it in your request middleware or
client (`'Basic ' + btoa(username + ':' + password)`).

## Custom

```typescript
import type { CustomAuthentication } from '@stepper-io/core';

const auth: CustomAuthentication = {
  type: 'custom',
  fields: [
    { key: 'workspace_id', type: 'string', required: true, label: 'Workspace' },
  ],
  custom: {
    redirectUrl: 'https://example.com/connect',
    handleReturnUrl: async (context) => {
      // exchange the return-url query params for credentials
    },
    handleRefreshCredentials: async (context) => {
      // refresh logic, if needed
    },
  },
  test: async () => {
    // verify the stored credentials
  },
};
```

Use only when the upstream flow doesn't fit OAuth2 — for example, vendor
SSO flows or signed-redirect handshakes. Most apps will not need this.

## None

```typescript
import type { NoneAuthentication } from '@stepper-io/core';

const auth: NoneAuthentication = {
  type: 'none',
  test: async () => ({ ok: true }),
};
```

For apps that don't need user credentials at all (e.g. public APIs).
There are no `fields` and `context.auth` is empty.

## Label rules

- The label **must** include the app name so users with multiple
  connections can distinguish them.
- Format: `'{App Name} ({identifier})'` with a fallback to just
  `'{App Name}'`.
- Prefer short, human-readable identifiers (email, display name,
  workspace name) — never a URL or token.
- When `label` is a function and might throw, wrap the body in
  `try/catch` and fall back to the app name.
