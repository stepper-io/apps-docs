---
title: OAuth2 Authentication
slug: guides/authentication-oauth2
summary: Author OAuth2 authentication for an app.
category: authentication
---

# OAuth2 Authentication

How to implement OAuth2 authentication for Stepper apps.

## When to Use

- The API uses OAuth2
- The API requires user-level authorization with specific scopes

## Label Rules

- Label **must** always include the app name
- Format: `{App Name} ({identifier})` with fallback to just `{App Name}`
- Identifiers should be short and human-readable (email, name, display_name) — never URLs or long tokens
- Wrap async labels in try-catch, fallback to app name
- Prefer: email > name > account identifier from test response
- Preferred approach: use `appClient` from `api.ts` to call a user/account endpoint
- Alternative: if `storeTestResult: true`, use `context.input` to access test result data
- `context.auth` only contains values from `authentication.fields` — only use if a relevant human-readable field exists

See [reference/authentication](../reference/authentication.md) for the
full `OAuth2Authentication` type, including PKCE, `clientCredentialsIn`,
and `detectOAuth2Error`.

## Client credentials (CLIENT_ID / CLIENT_SECRET)

Every OAuth2 app needs two env vars set on the app before the OAuth
flow will work:

- `CLIENT_ID` — the OAuth client ID issued by the upstream provider
- `CLIENT_SECRET` — the OAuth client secret issued by the upstream
  provider

These names are fixed — not namespaced, not app-prefixed. The runtime
reads them directly from `context.env.CLIENT_ID` and
`context.env.CLIENT_SECRET` when exchanging and refreshing tokens.

Set them with the CLI (run from inside the app directory):

```sh
stpr-apps env set CLIENT_ID=your-client-id
stpr-apps env put CLIENT_SECRET
```

`env put` masks keystrokes so the secret never lands in shell history.
See [guides/environment-variables](./environment-variables.md) for the
full env-var workflow — `.env` files, `--stdin`, listing, per-version
overrides, and the MCP equivalents.

Both vars must be set **before** you trigger the test connection or
the first OAuth handshake — without them the token exchange will fail.

## Implementation Template

### Standard OAuth2

```typescript
// src/auth.ts
import type { Context } from '@stepper-io/core';
import { appClient, BASE_URL } from './api';

export const authentication = {
  type: 'oauth2' as const,
  oauth2: {
    authorizationUrl: 'https://app.example.com/oauth/authorize',
    accessTokenUrl: 'https://api.example.com/oauth/token',
    refreshAccessTokenUrl: 'https://api.example.com/oauth/token',
    scopes: ['read', 'write'],
    // enablePkce: true,  // Add if API supports PKCE
  },
  label: async (context: Context) => {
    try {
      const client = appClient(context);
      const response = await client.get(`${BASE_URL}/me`);
      if (response.ok) {
        const data = (await response.json()) as any;
        const identifier = data.email || data.name || data.display_name;
        return identifier ? `{App Name} (${identifier})` : '{App Name}';
      }
      return '{App Name}';
    } catch {
      return '{App Name}';
    }
  },
  test: async (context: Context) => {
    const response = await context.api.get('https://api.example.com/me', {
      headers: {
        Authorization: `Bearer ${context.auth.access_token}`,
        'Content-Type': 'application/json',
      },
    });

    if (!response.ok) {
      context.api.error.staleAuthentication('Failed to authenticate');
      return;
    }

    const data = (await response.json()) as any;
    return data;
  },
};
```

### Alternative: Using `storeTestResult`

If the test function already fetches user data, you can reuse it via `context.input` instead of making a separate API call:

```typescript
storeTestResult: true,
label: (context: Context) => {
  const identifier = context.input.email || context.input.name;
  return identifier ? `{App Name} (${identifier})` : '{App Name}';
},
```

### In index.ts

```typescript
import type { StepperApp } from '@stepper-io/core';
import { authentication } from './auth';
import { triggers } from './triggers';
import { actions } from './actions';

const app: StepperApp = {
  key: '{app-slug}',
  name: '{App Name}',
  // ...
  authentication,
  triggers,
  actions,
};

export default app;
```

## OAuth2 Access Token Usage

With OAuth2, the access token is at `context.auth.access_token`:

```typescript
export const makeRequestHeaders = (context: Context) => {
  return {
    Authorization: `Bearer ${context.auth.access_token}`,
    'Content-Type': 'application/json',
  };
};
```

## OAuth2 with Additional Fields

Some OAuth2 APIs need extra fields (e.g., subdomain, workspace):

```typescript
export const authentication = {
  type: 'oauth2' as const,
  oauth2: {
    authorizationUrl: (context) =>
      `https://${context.input.subdomain}.example.com/oauth/authorize`,
    accessTokenUrl: (context) =>
      `https://${context.input.subdomain}.example.com/oauth/token`,
    refreshAccessTokenUrl: (context) =>
      `https://${context.input.subdomain}.example.com/oauth/token`,
    scopes: ['read', 'write'],
  },
  fields: [
    {
      key: 'subdomain',
      type: 'string',
      required: true,
      label: 'Subdomain',
      helpText: 'Your account subdomain',
    },
  ],
  // ...
};
```

## Error Handling

Use `context.api.error.staleAuthentication()` for 401 responses to trigger token refresh:

```typescript
if (response.status === 401) {
  context.api.error.staleAuthentication('Authentication expired');
  return;
}
```

## Testing

OAuth2 test connections cannot be created via the CLI — the OAuth flow
requires a browser. Create the connection through the Stepper UI; once
it exists you can list it and invoke actions against it via the CLI /
MCP. See [guides/testing](./testing.md).

## Common Mistakes

- Forgetting to set the `CLIENT_ID` / `CLIENT_SECRET` env vars on the
  app — the token exchange will fail with an opaque error. See
  [Client credentials](#client-credentials-client_id--client_secret).
- Forgetting to include `refreshAccessTokenUrl` (needed for token refresh)
- Using `throw new Error()` instead of `context.api.error.staleAuthentication()` for 401s
- Not requesting sufficient scopes (e.g., `admin` scope needed for webhooks)
