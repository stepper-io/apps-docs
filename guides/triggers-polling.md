---
title: Polling Triggers
slug: guides/triggers-polling
summary: Triggers that periodically poll an API for new or updated items.
category: triggers
---

# Polling Triggers

How to implement polling triggers that periodically check for new data.

## When to Use

- You need to periodically check for new/updated resources

For the `PollingTrigger`, `PaginatedResponse`, and `DropdownOption` type
definitions, see [reference/triggers — PollingTrigger](../reference/triggers.md#pollingtrigger).
The patterns below show how to use them.

## Implementation Template

```typescript
import type { Trigger } from '@stepper-io/core';
import { appClient, BASE_URL, handleApiError } from '../api';

export const newItem: Trigger = {
  key: 'new_item',
  name: 'New Item',
  description: 'Triggers when a new item is created.',
  type: 'polling',
  poll: {
    fields: [],
    invoke: async (context) => {
      const client = appClient(context);
      const page = context.input.nextCursor
        ? parseInt(context.input.nextCursor)
        : 1;

      const params = new URLSearchParams();
      params.set('page', page.toString());
      params.set('per_page', '50');
      params.set('sort', 'created_at');
      params.set('order', 'desc');

      const response = await client.get(
        `${BASE_URL}/items?${params.toString()}`,
      );

      await handleApiError(response);
      const data = (await response.json()) as any;

      const items = data.items.map((item: any) => ({
        id: item.id,
        label: item.name || item.id,
        value: item,
      }));

      return {
        items,
        hasMore: data.pagination.page < data.pagination.total_pages,
        nextCursor:
          data.pagination.page < data.pagination.total_pages
            ? (data.pagination.page + 1).toString()
            : null,
      };
    },
  },
};
```

## With Filter Fields

```typescript
poll: {
  fields: [
    {
      key: 'category',
      type: 'dropdown',
      label: 'Category',
      required: false,
      helpText: 'Only trigger for items in this category.',
      options: getCategories,
    },
    {
      key: 'status',
      type: 'dropdown',
      label: 'Status',
      required: false,
      helpText: 'Filter by status.',
      options: [
        { id: 'active', label: 'Active' },
        { id: 'inactive', label: 'Inactive' },
      ],
    },
  ],
  invoke: async context => {
    const { category, status } = context.input;
    const client = appClient(context);

    const params = new URLSearchParams();
    params.set('sort', 'created_at');
    params.set('order', 'desc');
    params.set('per_page', '50');

    if (category) params.set('category_id', category);
    if (status) params.set('status', status);

    if (context.input.nextCursor) {
      params.set('page', context.input.nextCursor);
    }

    const response = await client.get(
      `${BASE_URL}/items?${params.toString()}`,
    );
    await handleApiError(response);
    const data = (await response.json()) as any;

    return {
      items: data.items.map((item: any) => ({
        id: item.id,
        label: item.name,
        value: item,
      })),
      hasMore: data.has_more || false,
      nextCursor: data.next_cursor || null,
    };
  },
},
```

## "Updated Item" Triggers

"Updated" triggers require special handling to avoid false positives. Most APIs set `updatedAt = createdAt` on creation, so without filtering, newly created items would also fire the "updated" trigger.

### When the API has both `createdAt` and `updatedAt` fields

Filter out items where either timestamp is null or `createdAt === updatedAt`, then use `id-updatedAt` for deduplication.

```typescript
const items = data.items
  .filter(
    (item: any) =>
      item.updated_at && item.created_at && item.created_at !== item.updated_at,
  )
  .map((item: any) => ({
    id: `${item.id}-${item.updated_at}`,
    label: item.name || item.id,
    value: item,
  }));
```

### When the API only has `updatedAt` (no `createdAt`)

Do NOT create a standalone "Updated" trigger — there is no way to distinguish updates from creations. Instead, create a combined "New or Updated" trigger that uses `${item.id}-${item.updated_at}` as the deduplication id.

## Key Points

1. **Type is `'polling'`** — no subscribe/unsubscribe needed
2. **Sort by creation/update date descending** — newest items first
3. **Use unique, stable IDs** — Stepper uses these to detect new items
4. **Support pagination** via `context.input.nextCursor`

## Testing

See [guides/testing](./testing.md) — `apps_test_run` (or
`stpr-apps dev test trigger`) executes your `poll.invoke` and returns a
sample page so you can verify item shape and dedup IDs.

## Common Mistakes

- Forgetting to sort by newest first (miss new items)
- Not handling pagination in the poll invoke
- Using non-unique IDs (causes duplicate triggers)
- For "updated" triggers, not including timestamp in the ID
- Creating a standalone "Updated" trigger when the API has no `createdAt` field (use "New or Updated" instead)
- Not filtering out newly created items in "Updated" triggers
