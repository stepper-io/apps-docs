---
title: Triggers Reference
slug: reference/triggers
summary: Every Trigger variant — polling, webhook, manual.
category: reference
---

# Triggers Reference

The `triggers` property on `StepperApp` is an array of `Trigger`s (or a
function that returns one).

```typescript
import type { Trigger } from '@stepper-io/core';

export type Trigger = PollingTrigger | WebhookTrigger | ManualTrigger;
```

## `BaseTrigger` (shared by polling and webhook)

```typescript
interface BaseTrigger {
  key: string;
  name: string;
  description: string;
  poll: CallableList<PaginatedResponse, any>;
  intervalMinutes?: number;
  icon?: string;
  hidden?: boolean;
}
```

| Property          | Notes                                                                                                                                                                               |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `key`             | snake_case identifier.                                                                                                                                                              |
| `name`            | Editor display name.                                                                                                                                                                |
| `description`     | One-line description.                                                                                                                                                               |
| `poll`            | A `Callable` with `fields` + `invoke` returning `PaginatedResponse`. For polling triggers this is the live runtime; for webhook triggers this generates sample data for the editor. |
| `intervalMinutes` | Override the default poll interval. Stepper picks a sensible default if omitted.                                                                                                    |
| `icon`            | Optional icon URL.                                                                                                                                                                  |
| `hidden`          | Hide from the editor.                                                                                                                                                               |

## `PollingTrigger`

```typescript
import type { PollingTrigger } from '@stepper-io/core';

const newContact: PollingTrigger = {
  key: 'new_contact',
  name: 'New Contact',
  description: 'Triggers when a contact is created.',
  type: 'polling',
  intervalMinutes: 5,
  poll: {
    fields: [],
    invoke: async (context) => {
      return {
        items: [{ id: 'c_1', label: 'Alice', value: { id: 'c_1' } }],
        hasMore: false,
        nextCursor: null,
      };
    },
  },
};
```

Stepper calls `poll.invoke` on a schedule. New items (by `id`) start a
workflow run.

See [guides/triggers-polling](../guides/triggers-polling.md).

## `WebhookSourceTrigger` — `eventSource: 'webhook'`

```typescript
import type { WebhookSourceTrigger } from '@stepper-io/core';

const trigger: WebhookSourceTrigger = {
  key: 'new_contact_event',
  name: 'New Contact (webhook)',
  description: 'Triggers via upstream webhook.',
  type: 'webhook',
  eventSource: 'webhook',
  subscribe: async (context) => {
    return { hookId: 'hook_1' };
  },
  unsubscribe: async (context) => {
    // delete the upstream subscription
  },
  handleWebhook: async (context) => {
    return context.input.webhookPayload.body;
  },
  poll: {
    fields: [],
    invoke: async () => ({ items: [], hasMore: false, nextCursor: null }),
  },
};
```

The webhook payload is the source of truth. `handleWebhook` receives
`context.input.webhookPayload` and returns the event data (or `null` to
skip).

## `WebhookPollSourceTrigger` — `eventSource: 'poll'`

```typescript
import type { WebhookPollSourceTrigger } from '@stepper-io/core';

const trigger: WebhookPollSourceTrigger = {
  key: 'new_issue_instant',
  name: 'New Issue (instant)',
  description:
    'Webhook tells us to fetch; the poll function does the fetching.',
  type: 'webhook',
  eventSource: 'poll',
  subscribe: async () => ({ hookId: 'hook_2' }),
  unsubscribe: async () => undefined,
  poll: {
    fields: [],
    invoke: async () => ({ items: [], hasMore: false, nextCursor: null }),
  },
};
```

Use when the webhook payload only contains an ID and you need to fetch
full data via the API after each event. The webhook fires the same
`poll.invoke` you'd use for polling.

## Webhook-specific properties

| Property        | Type                                              | Notes                                                                                                     |
| --------------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `subscribe`     | `(ctx) => { hookId: string \| number }`           | Called once when the trigger is added. Register the upstream webhook; return its ID for cleanup.          |
| `unsubscribe`   | `(ctx) => any`                                    | Called when the trigger is removed. Receives `context.input.hookId`.                                      |
| `handleWebhook` | `(ctx) => any` — only on `eventSource: 'webhook'` | Maps `context.input.webhookPayload` to event data. Return `null` to drop the event.                       |
| `disableListen` | `boolean`                                         | Skip listening to the URL Stepper would normally provision. Use only when the upstream calls a fixed URL. |

## `WebhookPayload`

```typescript
import type { WebhookPayload } from '@stepper-io/core';

const payload: WebhookPayload = {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  query: { token: 'abc' },
  body: { event: 'created', id: 'c_1' },
  raw: '{"event":"created","id":"c_1"}',
};
```

The `body` is parsed JSON where possible; `raw` is the original string
(useful for HMAC verification).

## `ManualTrigger`

```typescript
import type { ManualTrigger } from '@stepper-io/core';

const runNow: ManualTrigger = {
  key: 'run_now',
  name: 'Run Now',
  description: 'Trigger the workflow manually.',
  type: 'manual',
  fields: [{ key: 'note', type: 'string', required: false, label: 'Note' }],
};
```

The user starts the workflow with a button. `fields` defines what they
enter at run time; values arrive on `context.input` of the downstream
steps.

## `poll` always required (for polling and webhook)

Even pure webhook triggers must declare `poll` — the editor calls it to
generate sample data for users designing downstream steps. At minimum:

```typescript
const samples = {
  fields: [],
  invoke: async () => ({ items: [], hasMore: false, nextCursor: null }),
};
```

For better UX, return real sample items shaped to match what
`handleWebhook` returns. Or supply `poll.exampleItem` for a single
sample without an API call. `exampleItem` accepts either a static
example object or a function `(context) => example` returning one (see
[guides/triggers-webhook](../guides/triggers-webhook.md#exampleitem-when-polling-isnt-available-for-sample-data)).
