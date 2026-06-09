---
title: Manual REST API Client
slug: guides/api-client-manual
summary: Hand-written REST client for APIs without an OpenAPI spec.
category: api-client
---

# Manual REST API Client

How to implement a manual API client when OpenAPI types are not available.

## When to Use

- The API does not have an OpenAPI/Swagger specification
- You're building a quick MVP without typed paths
- This is the fallback when [`openapi-fetch`](./api-client-openapi-fetch.md) cannot be used

## Implementation Template

### Basic manual client (api.ts)

```typescript
import type { Context, PaginatedResponse } from '@stepper-io/core';

export const BASE_URL = 'https://api.example.com/v1';

export const makeRequestHeaders = (context: Context) => {
  return {
    Authorization: `Bearer ${context.auth.api_key}`,
    'Content-Type': 'application/json',
  };
};

export const appClient = (context: Context) => {
  const { api } = context;

  const makeRequest = async (url: string, options: RequestInit = {}) => {
    return api.request(url, {
      ...(options as any),
      headers: {
        ...makeRequestHeaders(context),
        ...(options.headers as Record<string, string>),
      },
    });
  };

  return {
    get: (url: string, options?: RequestInit) =>
      makeRequest(url, { ...options, method: 'GET' }),
    post: (url: string, data?: any, options?: RequestInit) =>
      makeRequest(url, {
        ...options,
        method: 'POST',
        body: data ? JSON.stringify(data) : undefined,
      }),
    put: (url: string, data?: any, options?: RequestInit) =>
      makeRequest(url, {
        ...options,
        method: 'PUT',
        body: data ? JSON.stringify(data) : undefined,
      }),
    patch: (url: string, data?: any, options?: RequestInit) =>
      makeRequest(url, {
        ...options,
        method: 'PATCH',
        body: data ? JSON.stringify(data) : undefined,
      }),
    delete: (url: string, options?: RequestInit) =>
      makeRequest(url, { ...options, method: 'DELETE' }),
  };
};
```

### With dynamic base URL

When the base URL varies per account:

```typescript
export const getBaseUrl = (context: Context): string => {
  return context.auth.api_url || 'https://api.example.com';
};

export const appClient = (context: Context) => {
  const { api } = context;
  const baseUrl = getBaseUrl(context);

  const makeRequest = async (url: string, options: RequestInit = {}) => {
    return api.request(`${baseUrl}${url}`, {
      ...(options as any),
      headers: {
        ...makeRequestHeaders(context),
        ...(options.headers as Record<string, string>),
      },
    });
  };

  return {
    get: (url: string, options?: RequestInit) =>
      makeRequest(url, { ...(options as any), method: 'GET' }),
    post: (url: string, data?: any, options?: RequestInit) =>
      makeRequest(url, {
        ...(options as any),
        method: 'POST',
        body: data ? JSON.stringify(data) : undefined,
      }),
    // ...put, patch, delete follow the same pattern
  };
};
```

### Error handling helper

```typescript
export const handleApiError = async (response: Response) => {
  if (!response.ok) {
    let errorData: any = {};
    try {
      errorData = (await response.json()) as any;
    } catch {
      throw new Error(`API Error: ${response.status} ${response.statusText}`);
    }

    const message = errorData.message || errorData.error || 'Unknown error';
    throw new Error(`API Error: ${message}`);
  }

  return response;
};
```

### Test function

```typescript
export const testApiKey = async (context: Context) => {
  const client = appClient(context);
  const response = await client.get(`${BASE_URL}/auth/health`);
  await handleApiError(response);
  return await response.json();
};
```

## Usage in Actions

```typescript
import { appClient, BASE_URL, handleApiError } from '../api';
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
      const client = appClient(context);

      const response = await client.post(`${BASE_URL}/items`, {
        name: context.input.name,
      });

      await handleApiError(response);
      return await response.json();
    },
  },
};
```

## Common Mistakes

- Not using `context.api.request()` for all HTTP calls (bypasses Stepper's infrastructure)
- Forgetting to `JSON.stringify` the body in POST/PUT/PATCH
- Not casting options as `any` when spreading (TypeScript compatibility)
- Using `fetch` directly instead of `context.api.request`
