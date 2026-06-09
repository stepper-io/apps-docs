---
title: Async Actions
slug: guides/actions-async
summary: Long-running operations and timer-based delays.
category: actions
---

# Async Actions

How to implement actions that complete asynchronously via webhook callbacks.

## When to Use

Use async actions for operations that don't return data immediately:

- **Long-running jobs** — external processing that takes seconds to minutes
- **Delays / timers** — pausing a workflow for a specified duration
- **Sub-workflows** — calling another workflow component and waiting for its result
- **Approval flows** — waiting for a human to approve or reject

For the `AsyncAction` type definition, see
[reference/actions](../reference/actions.md#asyncaction--async-true).

The `invoke` function returns expiry metadata (or `undefined`), **not** the result data. Result data arrives later via the webhook callback.

## How Data Returns

Async actions use `api.notificationUrl()` to create webhook callback URLs:

```typescript
const { success, failure } = await api.notificationUrl();
```

This returns two URLs:

- **`success`** — the external service POSTs result data here on success
- **`failure`** — the external service POSTs error data here on failure

Flow:

1. `invoke` calls `api.notificationUrl()` to get callback URLs
2. `invoke` passes the URLs to the external service (or the framework uses them internally)
3. The external service does its work asynchronously
4. The external service POSTs result data to the `success` or `failure` URL
5. The dispatcher receives the callback and resumes the workflow with the result data

## Template: Callback-Based Async Action

Use this pattern when an external service will POST results back to you. Pass the `success` and `failure` URLs to the external service.

```typescript
import type { Action, Context } from '@stepper-io/core';

export const runLongJob: Action = {
  key: 'run_long_job',
  name: 'Run Long Job',
  description: 'Starts a long-running job and waits for the result.',
  verb: 'create',
  async: true,
  call: {
    fields: [
      {
        key: 'job_type',
        type: 'dropdown',
        required: true,
        label: 'Job Type',
        options: [
          { id: 'process', label: 'Process' },
          { id: 'export', label: 'Export' },
        ],
      },
    ],
    invoke: async (context: Context) => {
      const { input, api } = context;
      const client = appClient(context);
      const { success, failure } = await api.notificationUrl();

      const response = await client.post(`${BASE_URL}/jobs`, {
        type: input.job_type,
        callback_url: success,
        error_callback_url: failure,
      });
      await handleApiError(response);

      // Return expiry metadata, NOT the result data
      return {
        expiresAt: Date.now() + 30 * 60 * 1000, // 30 minute timeout
      };
    },
  },
};
```

## Template: Timer-Based Async Action

Use this pattern for delays or timers. The framework automatically resolves the action when the expiry time is reached.

```typescript
import type { Action } from '@stepper-io/core';

export const wait: Action = {
  key: 'wait',
  name: 'Wait',
  description: 'Pauses the workflow for a specified amount of time.',
  verb: 'create',
  async: true,
  call: {
    fields: [
      {
        key: 'minutes',
        type: 'number',
        required: true,
        label: 'Minutes',
        default: '5',
      },
    ],
    invoke: async ({ input, api }) => {
      // `minutes` is a number field, so it arrives as a number at runtime.
      const expiryTime = Date.now() + input.minutes * 60 * 1000;

      // Must still call notificationUrl() even for timer-based actions
      await api.notificationUrl();

      return {
        expiresAt: expiryTime,
        treatExpiryAsSuccess: true,
      };
    },
  },
};
```

## Key Rules

1. **Set `async: true`** on the action — this tells the framework the action completes asynchronously
2. **Call `api.notificationUrl()`** in `invoke` — required even for timer-based actions
3. **Return expiry metadata, not result data** — `invoke` returns `{ expiresAt?, treatExpiryAsSuccess? }` or `undefined`
4. **`expiresAt`** is a Unix timestamp in **milliseconds** (`Date.now()` based)
5. **`treatExpiryAsSuccess`** — when `true`, expiry resolves the action as successful (for timers); when `false` or omitted, expiry is treated as a failure (for callbacks that timed out)

## Testing

The test surface returns immediately with the expiry metadata; the
action enters a "pending callback" state and the eventual callback is
not yet exercised. To validate the callback path end-to-end, attach the
action to a workflow in the UI and trigger it there. See
[guides/testing](./testing.md).

## Common Mistakes

- Forgetting `async: true` on the action definition (action runs as synchronous, callback URLs are never used)
- Not calling `api.notificationUrl()` in `invoke` (required to register the callback, even for timers)
- Returning result data from `invoke` instead of expiry metadata
- Using seconds instead of milliseconds for `expiresAt`
- Setting `treatExpiryAsSuccess: true` on callback-based actions (expiry should be a failure/timeout for callbacks)
