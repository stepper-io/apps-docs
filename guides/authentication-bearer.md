---
title: Bearer / API Key Authentication
slug: guides/authentication-bearer
summary: Author bearer-token or API-key auth for an app.
category: authentication
---

# Bearer Token / API Key Authentication

How to implement Bearer token or API key authentication for Stepper apps.

## When to Use

- The API supports API key or Bearer token authentication

## Label Rules

- Label **must** always include the app name
- Format: `{App Name} ({identifier})` with fallback to just `{App Name}`
- Identifiers should be short and human-readable (email, name, display_name) — never URLs or long tokens
- Wrap async labels in try-catch, fallback to app name
- Prefer: email > name > account identifier from test response
- `context.auth` only contains values from `authentication.fields` — only use if a relevant human-readable field exists

See [reference/authentication](../reference/authentication.md) for the
full `BearerAuthentication` type and shared base properties.

## Implementation Template

### With API test endpoint (preferred)

When the API has a health / me / whoami endpoint to verify the key:

```typescript
const app: StepperApp = {
  // ...
  authentication: {
    type: 'bearer',
    fields: [
      {
        key: 'api_key',
        type: 'password',
        required: true,
        label: 'API Key',
        helpText: 'Your {App Name} API Key',
        instructions:
          'Find your API key in your {App Name} dashboard under Settings > API Keys',
      },
    ],
    label: async (context) => {
      try {
        const user = await testApiKey(context);
        const identifier = user.email || user.name;
        return identifier ? `{App Name} (${identifier})` : '{App Name}';
      } catch {
        return '{App Name}';
      }
    },
    test: async (context) => {
      await testApiKey(context);
    },
  },
};
```

### Without API test endpoint

When there's no endpoint to verify the key or identify the account, add `account_name`:

```typescript
authentication: {
  type: 'bearer',
  fields: [
    {
      key: 'api_key',
      type: 'password',
      required: true,
      label: 'API Key',
    },
    {
      key: 'account_name',
      type: 'string',
      required: false,
      label: 'Name',
      helpText: 'Enter a name to identify this account in Stepper',
    },
  ],
  label: context => {
    return context.auth.account_name
      ? `{App Name} (${context.auth.account_name})`
      : '{App Name}';
  },
  test: async context => {
    await testApiKey(context);
  },
},
```

### With custom base URL

When the API URL varies per account:

```typescript
authentication: {
  type: 'bearer',
  fields: [
    {
      key: 'api_key',
      type: 'password',
      required: true,
      label: 'API Key',
    },
    {
      key: 'api_url',
      type: 'string',
      required: true,
      label: 'API URL',
      helpText: 'Your API URL (e.g., https://youraccountname.api-us1.com)',
    },
  ],
  // ...
},
```

## API Header Patterns

Different APIs use different header names:

```typescript
// Standard Bearer token
'Authorization': `Bearer ${context.auth.api_key}`

// Custom header
'X-Api-Key': context.auth.api_key

// Custom header (alternate)
'Api-Token': context.auth.api_key
```

The `makeRequestHeaders` function in `api.ts` should match the API's expected header format.

## Test Function Pattern

```typescript
export const testApiKey = async (context: Context) => {
  const client = appClient(context);
  const response = await client.get(`${BASE_URL}/auth/health`);

  if (!response.ok) {
    throw new Error(`Authentication failed: ${response.statusText}`);
  }

  return await response.json();
};
```

## Testing

See [guides/testing](./testing.md) for how to create a bearer test
connection (the pairing handoff or env-ref flow) and invoke actions
against it.

## Common Mistakes

- Forgetting to add `account_name` field when no test endpoint exists
- Using wrong header format for the API (check docs for exact header name)
- Not wrapping the test function in try/catch when using it in `label`
