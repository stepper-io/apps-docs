---
title: Dynamic Dropdowns
slug: guides/fields-dropdowns
summary: Dropdown fields backed by static lists or paginated option getters.
category: fields
---

# Dynamic Dropdowns

How to implement dropdown fields with dynamic options for Stepper apps.

## When to Use

A `dropdown` is usually the better choice when a field holds an ID
that references another resource — the editor renders the option's
`label` so users pick by name instead of pasting a raw ID. Common
examples:

- Board IDs, List IDs, Project IDs, Workspace IDs
- User IDs, Team IDs, Organization IDs, Member IDs
- Any reference to another entity (Status IDs, Category IDs, Tag IDs, Label IDs)
- Parent/child relationships
- Assignee/owner fields

A plain `string` or `text` field is fine for:

- Free-form text (title, description, notes)
- URLs, emails, phone numbers
- Search queries, custom values
- Dates, numbers, booleans

All dropdowns allow users to select a "custom" option which allows users to paste or pipe values from other steps in a similar way they can with string fields.

For the dropdown field, `DynamicList`, `PaginatedResponse`, and
`DropdownOption` type definitions, see
[reference/fields — Dropdown](../reference/fields.md#dropdown--single-value).
The patterns below show how to use them.

## Static Options

For fixed sets (priorities, statuses, etc.):

```typescript
{
  key: 'priority',
  type: 'dropdown',
  required: false,
  label: 'Priority',
  options: [
    { id: 'urgent', label: 'Urgent' },
    { id: 'high', label: 'High' },
    { id: 'normal', label: 'Normal' },
    { id: 'low', label: 'Low' },
  ],
}
```

## Dynamic Options (API-driven)

### Basic option getter

```typescript
// In api.ts
export const getBoards = async (
  context: Context,
): Promise<PaginatedResponse> => {
  const client = appClient(context);
  const page = context.input.nextCursor
    ? parseInt(context.input.nextCursor)
    : 1;

  const response = await client.get(
    `${BASE_URL}/boards?page=${page}&per_page=50`,
  );

  if (!response.ok) {
    throw new Error(`Failed to get boards: ${response.statusText}`);
  }

  const data = (await response.json()) as any;

  return {
    items: data.boards.map((board: any) => ({
      id: board.id,
      label: board.name,
      value: board,
    })),
    hasMore: data.meta.current_page < data.meta.last_page,
    nextCursor:
      data.meta.current_page < data.meta.last_page
        ? (data.meta.current_page + 1).toString()
        : null,
  };
};
```

### In the field definition

```typescript
import { getBoards } from '../api';

{
  key: 'board',
  type: 'dropdown',
  required: true,
  label: 'Board',
  options: getBoards,
}
```

## Dependent Dropdowns

When one dropdown depends on another's value, use the `dependencies` property. This is an explicit array of field keys that the options function relies on. The UI uses this to **clear the selected value and refetch options** whenever any dependency field changes.

```typescript
fields: [
  {
    key: 'board',
    type: 'dropdown',
    required: true,
    label: 'Board',
    options: getBoards,
  },
  {
    key: 'list',
    type: 'dropdown',
    required: true,
    label: 'List',
    dependencies: ['board'],  // Clears and refetches when board changes
    options: async context => getLists(context, context.input.board),
  },
],
```

Add **every field key** that the `options` function reads from `context.input` into `dependencies`.

### Option getter with dependency

When the dependency value is used in a **URL path segment** (e.g., `/boards/{boardId}/lists`), you MUST guard against `undefined`:

```typescript
export const getLists = async (
  context: Context,
  boardId?: string,
): Promise<PaginatedResponse> => {
  // Guard: return empty when dependency not yet satisfied
  if (!boardId) {
    return { items: [], hasMore: false, nextCursor: null };
  }

  const client = appClient(context);
  const params = new URLSearchParams();
  if (context.input.nextCursor) params.set('page', context.input.nextCursor);

  const response = await client.get(
    `${BASE_URL}/boards/${boardId}/lists?${params.toString()}`,
  );
  const data = (await response.json()) as any;

  return {
    items: data.lists.map((list: any) => ({
      id: list.id,
      label: list.name,
      value: list,
    })),
    hasMore: data.has_more || false,
    nextCursor: data.next_cursor || null,
  };
};
```

## Searchable Dropdowns

For dropdowns with many options (100+):

```typescript
{
  key: 'contact',
  type: 'dropdown',
  required: true,
  label: 'Contact',
  searchable: true,
  options: getContacts,
}
```

When `searchable: true` is set, the option getter MUST read `context.input.search` — either passing it to the API (preferred) or filtering results client-side. Otherwise the search box appears but typing does nothing.

### Server-side filtering (preferred)

```typescript
export const getContacts = async (
  context: Context,
): Promise<PaginatedResponse> => {
  const client = appClient(context);
  const search = context.input.search;
  const params = new URLSearchParams();

  if (search) params.set('q', search);
  if (context.input.nextCursor) params.set('page', context.input.nextCursor);

  const response = await client.get(
    `${BASE_URL}/contacts?${params.toString()}`,
  );
  const data = (await response.json()) as any;

  return {
    items: data.contacts.map((c: any) => ({
      id: c.id,
      label: `${c.first_name} ${c.last_name}`.trim() || c.email || c.id,
      value: c,
    })),
    hasMore: data.pagination.page < data.pagination.total_pages,
    nextCursor:
      data.pagination.page < data.pagination.total_pages
        ? (data.pagination.page + 1).toString()
        : null,
  };
};
```

## Multiple Selection

```typescript
{
  key: 'labels',
  type: 'dropdown',
  required: false,
  label: 'Labels',
  multiple: true,
  options: getLabels,
}
```

Access in invoke: `context.input.labels` is an array of IDs.

## Dropdown Values Are Raw IDs

When a user selects a dropdown option, `context.input.{fieldKey}` contains the raw `id` value (not the full option object):

```typescript
invoke: async (context: Context) => {
  const body = {
    board_id: context.input.board, // Raw ID string
    list_id: context.input.list, // Raw ID string
    title: context.input.title, // Free text
  };
  // ...
};
```

## Testing

See [guides/testing](./testing.md) — the `apps_test_parameters` tool
runs your option getter end-to-end and surfaces shape errors, 404s on
dependent dropdowns, and empty results.

## Common Mistakes

- Using `string` for ID fields where a `dropdown` would let users pick by name
- Not returning `PaginatedResponse` format (must have `items`, `hasMore`, `nextCursor`)
- Forgetting `nextCursor: null` when there are no more pages
- Not handling pagination in option getters
- Not declaring `dependencies` when a dropdown depends on another field
- Treating dropdown values as objects instead of raw IDs
- Not guarding dependent option getters against `undefined` (URL becomes `/resource/undefined/children` and returns 404)
- Setting `searchable: true` without reading `context.input.search` in the option getter
