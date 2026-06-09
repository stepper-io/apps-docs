---
title: Actions Overview
slug: guides/actions
summary: Verbs (create / update / delete / lookup / list), fields, invoke patterns.
category: actions
---

# Actions Overview

How to implement CRUD actions for Stepper apps.

## When to Use

Every Stepper app needs actions. Actions are functions that perform tasks — create, update, delete, or look up resources.

See [reference/actions](../reference/actions.md) for the full `Action`
union and every variant.

## Action Verbs

| Verb     | Use Case                  | HTTP Method | Returns             |
| -------- | ------------------------- | ----------- | ------------------- |
| `create` | Create new resources      | POST        | Created object      |
| `update` | Modify existing resources | PUT/PATCH   | Updated object      |
| `delete` | Remove resources          | DELETE      | Success/empty       |
| `lookup` | Find single resource      | GET         | Single object       |
| `list`   | Find multiple resources   | GET         | `PaginatedResponse` |

## Create Action Template

```typescript
import type { Action, Context } from '@stepper-io/core';
import { appClient, BASE_URL, handleApiError, getCategories } from '../api';

export const createItem: Action = {
  key: 'create_item',
  name: 'Create Item',
  description: 'Creates a new item.',
  verb: 'create',
  call: {
    fields: [
      {
        key: 'name',
        type: 'string',
        required: true,
        label: 'Name',
        helpText: 'The name of the item.',
      },
      {
        key: 'description',
        type: 'text',
        required: false,
        label: 'Description',
        helpText: 'A description of the item.',
      },
      {
        key: 'category',
        type: 'dropdown',
        required: false,
        label: 'Category',
        options: getCategories,
      },
    ],
    invoke: async (context: Context) => {
      const client = appClient(context);
      const body: any = {
        name: context.input.name,
      };

      if (context.input.description) {
        body.description = context.input.description;
      }
      if (context.input.category) {
        body.category_id = context.input.category;
      }

      const response = await client.post(`${BASE_URL}/items`, body);
      await handleApiError(response);
      return await response.json();
    },
  },
};
```

## Update Action Template

```typescript
export const updateItem: Action = {
  key: 'update_item',
  name: 'Update Item',
  description: 'Updates an existing item.',
  verb: 'update',
  call: {
    fields: [
      {
        key: 'item',
        type: 'dropdown',
        required: true,
        label: 'Item',
        options: getItems,
        searchable: true,
      },
      {
        key: 'name',
        type: 'string',
        required: false,
        label: 'Name',
      },
    ],
    invoke: async (context: Context) => {
      const client = appClient(context);
      const body: any = {};

      if (context.input.name) {
        body.name = context.input.name;
      }

      const response = await client.patch(
        `${BASE_URL}/items/${context.input.item}`,
        body,
      );
      await handleApiError(response);
      return await response.json();
    },
  },
};
```

## Delete Action Template

```typescript
export const deleteItem: Action = {
  key: 'delete_item',
  name: 'Delete Item',
  description: 'Deletes an item.',
  verb: 'delete',
  call: {
    fields: [
      {
        key: 'item',
        type: 'dropdown',
        required: true,
        label: 'Item',
        options: getItems,
        searchable: true,
      },
    ],
    invoke: async (context: Context) => {
      const client = appClient(context);
      const response = await client.delete(
        `${BASE_URL}/items/${context.input.item}`,
      );
      await handleApiError(response);
      return { success: true };
    },
  },
};
```

## List Action Template

List actions return a `PaginatedResponse`. `context.input.nextCursor`
and `context.input.search` are provided automatically.

```typescript
export const listItems: Action = {
  key: 'list_items',
  name: 'List Items',
  description: 'List items in the workspace.',
  verb: 'list',
  call: {
    fields: [
      {
        key: 'status',
        type: 'dropdown',
        required: false,
        label: 'Status',
        options: [
          { id: 'active', label: 'Active' },
          { id: 'archived', label: 'Archived' },
        ],
      },
    ],
    invoke: async (context: Context) => {
      const client = appClient(context);
      const params = new URLSearchParams();
      if (context.input.status) params.set('status', context.input.status);
      if (context.input.nextCursor)
        params.set('cursor', String(context.input.nextCursor));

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
        hasMore: Boolean(data.next_cursor),
        nextCursor: data.next_cursor ?? null,
      };
    },
  },
};
```

For user-searchable lists (a search box in the editor), add
`searchable: true` and read `context.input.search`:

```typescript
export const searchItems: Action = {
  key: 'search_items',
  name: 'Search Items',
  description: 'Search items by query.',
  verb: 'list',
  searchable: true,
  call: {
    fields: [],
    invoke: async (context: Context) => {
      const q = context.input.search ?? '';
      // call the API's search endpoint with q
      return { items: [], hasMore: false, nextCursor: null };
    },
  },
};
```

## Create-Option Action Template

A `create-option` action backs a dropdown that lets the user create new
options inline. The dropdown declares
`create: { action: 'create_label' }`; when the user clicks "+ Create
new", the editor runs this action and uses its result as the new option.

```typescript
export const createLabel: Action = {
  key: 'create_label',
  name: 'Create Label',
  description: 'Create a label (used by the Labels dropdown).',
  verb: 'create-option',
  hidden: true,
  call: {
    fields: [
      { key: 'name', type: 'string', required: true, label: 'Label name' },
    ],
    invoke: async (context: Context) => {
      const client = appClient(context);
      const response = await client.post(`${BASE_URL}/labels`, {
        name: context.input.name,
      });
      await handleApiError(response);
      const data = (await response.json()) as any;
      return { id: data.id, label: data.name };
    },
  },
};
```

Create-option actions are usually `hidden: true` — they only surface
inside the dropdown context.

## Async Actions

For long-running operations that complete via webhook callback or
timer, set `async: true` and return expiry metadata. See
[guides/actions-async](./actions-async.md).

## Key Rules

1. **Prefer dropdowns for ID fields** — a field that holds the ID of another resource is usually better as a `dropdown` so users pick by name (see [fields-dropdowns](./fields-dropdowns.md))
2. **Optional fields**: only include in request body if they have a value
3. **Use correct verb**: `create` for new, `update` for modify, `delete` for remove, `lookup` for single, `list` for paginated, `create-option` to back a dropdown's `create` button

## Empty Value Checking

For optional fields, use proper null/undefined checks:

```typescript
// CORRECT: AND operator
if (value !== undefined && value !== null) {
  body.field = value;
}

// WRONG: OR operator (always true!)
// if (value !== undefined || value !== null) { ... }

// Simple truthiness (excludes 0, false, '')
if (value) {
  body.field = value;
}
```

## Testing

See [guides/testing](./testing.md) for how to push and invoke actions
against the test surface.

## Common Mistakes

- Using `string` for ID fields where a `dropdown` would let users pick by name
- Forgetting to handle optional fields properly (including empty values in request)
- Not using `await handleApiError(response)` before parsing response
