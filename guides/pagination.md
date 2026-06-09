---
title: Pagination Patterns
slug: guides/pagination
summary: Cursor, offset, and ID-based pagination for option getters and list actions.
category: patterns
---

# Pagination Patterns

How to handle API pagination in Stepper apps.

## When to Use

Whenever fetching lists of resources from an API — in option getters, list actions, trigger polls, and search actions.

## Three Pagination Patterns

### 1. Cursor-based pagination

The API returns a cursor token for the next page.

```typescript
const params = new URLSearchParams();
params.set('limit', '50');

const cursor = context.input.nextCursor;
if (cursor) {
  params.set('cursor', cursor);
}

const response = await client.get(`${BASE_URL}/items?${params.toString()}`);
const data = await response.json();

return {
  items: data.results.map((item: any) => ({
    id: item.id,
    label: item.name,
    value: item,
  })),
  hasMore: data.has_more || false,
  nextCursor: data.next_cursor || null,
};
```

### 2. Offset / page-based pagination

The API uses page numbers or offset values.

```typescript
const page = context.input.nextCursor ? parseInt(context.input.nextCursor) : 1;

const params = new URLSearchParams();
params.set('page', page.toString());
params.set('per_page', '50');

const response = await client.get(`${BASE_URL}/items?${params.toString()}`);
const data = await response.json();

return {
  items: data.items.map((item: any) => ({
    id: item.id,
    label: item.name,
    value: item,
  })),
  hasMore: data.pagination.page < data.pagination.total_pages,
  nextCursor:
    data.pagination.page < data.pagination.total_pages
      ? (data.pagination.page + 1).toString()
      : null,
};
```

### 3. ID-based pagination

Use the last item's ID as cursor for the next page.

```typescript
const params = new URLSearchParams();
params.set('limit', '100');
params.set('orders[id]', 'ASC');

if (context.input.nextCursor) {
  params.set('id_greater', context.input.nextCursor);
}

const response = await client.get(`${BASE_URL}/contacts?${params.toString()}`);
const data = await response.json();

const items = data.contacts.map((c: any) => ({
  id: c.id,
  label: c.email,
}));

const hasMore = items.length === 100;
const nextCursor =
  hasMore && items.length > 0 ? items[items.length - 1].id : null;

return { items, hasMore, nextCursor };
```

## Helper Pattern for Offset Pagination

```typescript
const createPaginatedResponse = (
  items: any[],
  meta: any,
  currentOffset: string | undefined,
): PaginatedResponse => {
  const offset = parseInt(currentOffset || '0');
  const hasMore = meta?.total > (offset + 1) * items.length;
  const nextCursor = hasMore ? offset + 1 : null;

  return { items, hasMore, nextCursor };
};

const buildPaginationParams = (
  nextCursor: string | undefined,
): URLSearchParams => {
  const params = new URLSearchParams();
  if (nextCursor) params.set('offset', nextCursor);
  params.set('limit', '100');
  return params;
};
```

## Required Return Format

All pagination functions must return `PaginatedResponse`:

```typescript
export interface PaginatedResponse {
  items: DropdownOption[];
  hasMore?: boolean;
  nextCursor: string | number | null;
}
```

- `items`: Array of `{ id, label, value? }` objects
- `hasMore`: Whether more pages exist (defaults to false if omitted)
- `nextCursor`: Token/page for next request, or `null` if no more pages

## Key Points

1. **nextCursor is always string, number, or null** — convert page numbers to strings
2. **Access cursor via `context.input.nextCursor`** — automatically provided by Stepper
3. **Reasonable page sizes**: 50-100 items per page
4. **Always handle the first page** (when nextCursor is undefined/null)

## Common Mistakes

- Forgetting to handle first page (when no cursor is provided)
- Not converting page numbers to strings for `nextCursor`
- Setting `nextCursor` to the current page instead of the next page
- Not returning `null` for `nextCursor` when there are no more pages
- Using `hasMore: true` when there are actually no more pages (infinite loops)
