---
title: Webhook Triggers
slug: guides/triggers-webhook
summary: Real-time triggers via subscribe/unsubscribe and a webhook handler.
category: triggers
---

# Webhook Triggers

How to implement webhook triggers for Stepper apps.

## When to Use

- The API supports webhook registration (create/delete webhook endpoints)
- You want real-time event notifications

For the webhook trigger and `WebhookPayload` type definitions, see
[reference/triggers](../reference/triggers.md) (the `WebhookSourceTrigger`,
`WebhookPollSourceTrigger`, and `WebhookPayload` sections). The patterns
below show how to use them.

## Two Event Source Patterns

### `eventSource: 'webhook'` (recommended default)

Use when:

- Webhook payload contains sufficient data (the common case)
- Event data can be directly transformed from the payload
- No additional API calls needed to get the relevant data

```typescript
import type { WebhookTrigger, Context } from '@stepper-io/core';

export const newOrUpdatedContact: WebhookTrigger = {
  key: 'new_contact_upsert',
  name: 'New or Updated Contact',
  description: 'Triggers when a contact is created or updated.',
  type: 'webhook',
  eventSource: 'webhook',

  subscribe: async (context: Context) => {
    const client = appClient(context);
    const response = await client.post(`${BASE_URL}/webhooks`, {
      url: context.input.webhookUrl,
      events: ['contact.created', 'contact.updated'],
    });
    await handleApiError(response);
    const data = await response.json();
    return { hookId: data.webhook.id };
  },

  unsubscribe: async (context: Context) => {
    const client = appClient(context);
    await client.delete(`${BASE_URL}/webhooks/${context.input.hookId}`);
    return { success: true };
  },

  handleWebhook: async (context: Context) => {
    const webhookData = context.input.webhookPayload.body;
    const { list } = context.input;

    if (list) {
      const hasMatch = webhookData.contact.lists.some(
        (l: any) => l.id === list,
      );
      if (!hasMatch) return null; // Skip this event
    }

    return webhookData;
  },

  poll: {
    fields: [
      {
        key: 'list',
        type: 'dropdown',
        label: 'List',
        required: false,
        helpText: 'Filter by specific list.',
        options: getLists,
      },
    ],
    invoke: async (context) => {
      // Sample data — MUST match handleWebhook output shape
      const client = appClient(context);
      const response = await client.get(`${BASE_URL}/contacts?limit=3`);
      await handleApiError(response);
      const data = await response.json();

      return {
        items: data.contacts.map((c: any) => ({
          id: c.id,
          label: c.email,
          value: c,
        })),
        hasMore: false,
        nextCursor: null,
      };
    },
  },
};
```

### `eventSource: 'poll'` (webhook-triggered poll)

Only use when:

- Webhook payload contains minimal data (just an ID or event type)
- You need to fetch full data via API after the webhook fires

```typescript
export const newIssue: Trigger = {
  key: 'new_issue_instant',
  name: 'New Issue',
  description: 'Triggers when a new issue is created.',
  type: 'webhook',
  eventSource: 'poll',

  subscribe: async (context: Context) => {
    const client = appClient(context);
    const response = await client.post(`${BASE_URL}/webhooks`, {
      url: context.input.webhookUrl,
      events: ['issue.created'],
    });
    await handleApiError(response);
    const data = await response.json();
    return { hookId: data.id };
  },

  unsubscribe: async (context: Context) => {
    const client = appClient(context);
    await client.delete(`${BASE_URL}/webhooks/${context.input.hookId}`);
    return { success: true };
  },

  poll: {
    fields: [
      /* filter fields */
    ],
    invoke: async (context) => {
      const client = appClient(context);
      const response = await client.get(
        `${BASE_URL}/issues?sort=-created_at&limit=50`,
      );
      await handleApiError(response);
      const data = await response.json();
      return {
        items: data.issues.map((issue: any) => ({
          id: issue.id,
          label: issue.title,
          value: issue,
        })),
        hasMore: false,
        nextCursor: null,
      };
    },
  },
};
```

## `exampleItem` (when polling isn't available for sample data)

When the API doesn't have a polling endpoint that returns webhook-shaped data:

```typescript
poll: {
  fields: [/* filter fields */],
  exampleItem: (context) => ({
    id: '123',
    label: 'Example subscription',
    value: {
      data: {
        email: 'example@example.com',
        id: 'sub_00000000',
        status: 'active',
      },
      event_type: 'subscription.created',
    },
  }),
  invoke: () => ({
    items: [],
    hasMore: false,
    nextCursor: null,
  }),
},
```

## Subscribe/Unsubscribe Rules

1. **Subscribe MUST return `{ hookId: string | number }`** — stored for unsubscription
2. **Unsubscribe receives `context.input.hookId`** — automatically provided
3. **Check API spec** for webhook create/delete endpoint URLs
4. **webhookUrl** is at `context.input.webhookUrl`

## Data Shape Consistency (CRITICAL)

For `eventSource: 'webhook'`, the data shape from `poll.invoke` MUST match `handleWebhook` output.

## Always Define `poll`

Even for webhook triggers, always define `poll` with at least:

- `fields` array (can be empty `[]`)
- `invoke` function (for sample data)
- OR `exampleItem` function (if no polling endpoint)

## Testing

While you build a webhook trigger, validate the shape of your sample /
`exampleItem` data via the test surface (it runs the `poll.invoke`
path). End-to-end subscribe → event → handleWebhook → unsubscribe
testing happens in the Stepper UI — the CLI test surface does not yet
expose webhook subscribe / event playback. See
[guides/testing](./testing.md).

## Common Mistakes

- Not returning `{ hookId }` from subscribe
- Forgetting `poll` property on webhook triggers (required for sample data)
- Mismatched data shapes between `poll.invoke` and `handleWebhook`
- Not applying `poll.fields` filters in `handleWebhook` (return `null` to skip)
- Using `throw new Error` instead of `context.api.error.*` methods for API errors
- Using `eventSource: 'poll'` when the webhook payload already contains all the data
