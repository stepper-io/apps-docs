---
title: openapi-fetch Typed Client
slug: guides/api-client-openapi-fetch
summary: Fully typed REST client backed by an OpenAPI spec.
category: api-client
---

# openapi-fetch Typed Client

How to implement a fully typed API client using `openapi-fetch` with generated types.

## When to Use

- The API has an OpenAPI / Swagger specification
- This is the preferred approach when types are available

## Benefits

- Full TypeScript autocomplete for all API endpoints
- Compile-time validation of request/response types
- Automatic type inference from OpenAPI spec
- Less boilerplate code

## Setup

1. Generate `types.d.ts` from the OpenAPI spec (`npx openapi-typescript <spec-url> -o src/types.d.ts`)
2. Add `"openapi-fetch": "^0.9.0"` to `package.json` dependencies

## Implementation Template

### api.ts

```typescript
import createClient from 'openapi-fetch';
import type { paths } from './types';
import type { Context } from '@stepper-io/core';

export const BASE_URL = 'https://api.example.com';

export const makeRequestHeaders = (context: Context) => {
  return {
    Authorization: `Bearer ${context.auth.access_token}`,
    'Content-Type': 'application/json',
  };
};

export const createApiClient = (context: Context) => {
  return createClient<paths>({
    baseUrl: BASE_URL,
    headers: makeRequestHeaders(context),
    fetch: async (request) => {
      return context.api.request(request.url, {
        method: request.method,
        headers: request.headers,
        body: request.body,
      });
    },
  });
};
```

**CRITICAL**: Always include the custom `fetch` callback. This routes all requests through Stepper's fetch client for logging, error handling, and context propagation.

## Usage in Actions

```typescript
import { createApiClient } from '../api';
import type { Context, Action } from '@stepper-io/core';

export const createItem: Action = {
  key: 'create_item',
  name: 'Create Item',
  description: 'Creates a new item',
  verb: 'create',
  call: {
    fields: [
      /* ... */
    ],
    invoke: async (context: Context) => {
      const client = createApiClient(context);

      const { data, error } = await client.POST('/items', {
        body: {
          name: context.input.name,
          description: context.input.description,
        },
      });

      if (error) {
        throw new Error(`API Error: ${error.message || JSON.stringify(error)}`);
      }

      return data;
    },
  },
};
```

## Key API Methods

- `client.GET('/path')` — GET requests
- `client.POST('/path', { body: {...} })` — POST with body
- `client.PUT('/path', { body: {...} })` — PUT with body
- `client.PATCH('/path', { body: {...} })` — PATCH with body
- `client.DELETE('/path')` — DELETE requests

All methods return `{ data, error }` where types are inferred from the OpenAPI spec.

## Generating types.d.ts

```bash
npx openapi-typescript https://api.example.com/openapi.json -o src/types.d.ts
```

## Common Mistakes

- Forgetting the custom `fetch` callback (requests bypass Stepper's infrastructure)
- Not adding `openapi-fetch` to package.json dependencies
- Importing types incorrectly (should be `import type { paths } from './types'`)
- Not handling the `error` return from client methods
