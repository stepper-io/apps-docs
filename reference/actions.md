---
title: Actions Reference
slug: reference/actions
summary: Every Action variant — create / update / delete / lookup / list / create-option / async.
category: reference
---

# Actions Reference

The `actions` property on `StepperApp` is an array of `Action`s (or a
function that returns one). `Action` is a discriminated union keyed by
`verb` and `async`.

```typescript
import type { Action } from '@stepper-io/core';

export type Action =
  | DefaultAction // verb: 'create' | 'update' | 'delete' | 'lookup'
  | ListAction // verb: 'list'
  | SearchListAction // verb: 'list', searchable: true
  | CreateListOptionAction // verb: 'create-option'
  | AsyncAction; // async: true (with a default verb)
```

## Shared properties

Every variant carries these:

| Property      | Type                                                                        | Notes                                                                                                       |
| ------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `key`         | `string`                                                                    | snake_case. Becomes the action ID across the platform.                                                      |
| `name`        | `string`                                                                    | Human-readable name shown in the editor.                                                                    |
| `description` | `string`                                                                    | One-line description.                                                                                       |
| `verb`        | `'create' \| 'update' \| 'delete' \| 'lookup' \| 'list' \| 'create-option'` | Categorises the action; drives icons and grouping in the editor.                                            |
| `hidden`      | `boolean`                                                                   | Hide from the editor. Useful for actions that exist only to back a dropdown's `create: { action }`.         |
| `icon`        | `string`                                                                    | Optional icon URL to override the app icon for this action.                                                 |
| `aiHelp`      | `string`                                                                    | Extra context for AI assistants generating workflows. Plain-English description of when to use this action. |
| `cost`        | `number \| (ctx) => number`                                                 | Reported cost (rate-limit / quota units). Static or dynamic.                                                |
| `call`        | `Callable<…>`                                                               | The execution block. Shape varies by verb (see below).                                                      |

## `Callable`

```typescript
import type { Callable, Context } from '@stepper-io/core';

const call: Callable<{ id: string }, { name: string }> = {
  fields: [{ key: 'name', type: 'string', required: true, label: 'Name' }],
  invoke: async (context) => {
    return { id: 'x' };
  },
  exampleItem: { id: 'example', name: 'Example' },
  describe: async (context, response) => [
    { key: 'id', label: 'ID', example: 'x' },
  ],
};
```

- **`fields`** — input fields. See [reference/fields](./fields.md).
- **`invoke`** — runtime handler. Receives `Context`, returns the
  action's result.
- **`exampleItem`** — sample output used by the editor when no real run
  is available. Optional. Accepts either a static example object (as
  above) or a function `(context) => example` returning one.
- **`describe`** — optional function returning per-key labels/help/examples
  for the response. The editor uses this to label sub-fields when users
  reference this action's output downstream.

## `DefaultAction` — create / update / delete / lookup

```typescript
import type { Action } from '@stepper-io/core';

const createContact: Action = {
  key: 'create_contact',
  name: 'Create Contact',
  description: 'Create a new contact.',
  verb: 'create',
  call: {
    fields: [{ key: 'name', type: 'string', required: true, label: 'Name' }],
    invoke: async (context) => {
      return { id: 'c_123', name: context.input.name };
    },
  },
};
```

Pick the verb that matches what the action does:

| Verb     | HTTP method   | Returns               |
| -------- | ------------- | --------------------- |
| `create` | `POST`        | The created resource. |
| `update` | `PUT`/`PATCH` | The updated resource. |
| `delete` | `DELETE`      | Success indicator.    |
| `lookup` | `GET`         | A single resource.    |

## `ListAction` — verb: 'list'

```typescript
import type { Action } from '@stepper-io/core';

const listContacts: Action = {
  key: 'list_contacts',
  name: 'List Contacts',
  description: 'List contacts.',
  verb: 'list',
  call: {
    fields: [],
    invoke: async (context) => {
      return {
        items: [{ id: 'c_1', label: 'Alice' }],
        hasMore: false,
        nextCursor: null,
      };
    },
  },
};
```

`call.invoke` returns a `PaginatedResponse`. `context.input.nextCursor`
and `context.input.search` are automatically available.

## `SearchListAction` — verb: 'list', searchable: true

```typescript
import type { Action } from '@stepper-io/core';

const searchContacts: Action = {
  key: 'search_contacts',
  name: 'Search Contacts',
  description: 'Search contacts by query.',
  verb: 'list',
  searchable: true,
  call: {
    fields: [],
    invoke: async (context) => {
      const q = context.input.search ?? '';
      return {
        items: [{ id: 'c_1', label: `Match for ${q}` }],
        hasMore: false,
        nextCursor: null,
      };
    },
  },
};
```

Marks the list as user-searchable. The editor renders a search input
that populates `context.input.search`.

## `CreateListOptionAction` — verb: 'create-option'

```typescript
import type { Action } from '@stepper-io/core';

const createLabel: Action = {
  key: 'create_label',
  name: 'Create Label',
  description: 'Create a new label (used by the Labels dropdown).',
  verb: 'create-option',
  hidden: true,
  call: {
    fields: [
      { key: 'name', type: 'string', required: true, label: 'Label name' },
    ],
    invoke: async (context) => {
      return { id: 'lbl_1', label: context.input.name };
    },
  },
};
```

Pairs with a dropdown that declares `create: { action: 'create_label' }`.
The editor shows a "+ Create new" button on the dropdown that runs this
action and uses its result as the new option. These actions are usually
`hidden: true` so they only surface inside the dropdown context.

## `AsyncAction` — async: true

```typescript
import type { Action } from '@stepper-io/core';

const runJob: Action = {
  key: 'run_job',
  name: 'Run Job',
  description: 'Start a long-running job and wait for the result.',
  verb: 'create',
  async: true,
  call: {
    fields: [],
    invoke: async (context) => {
      const { success, failure } = await context.api.notificationUrl();
      // Hand `success` / `failure` to the upstream service.
      return { expiresAt: Date.now() + 30 * 60 * 1000 };
    },
  },
};
```

`invoke` returns expiry metadata (`{ expiresAt?, treatExpiryAsSuccess? }`)
instead of the result. The result arrives later via the
`api.notificationUrl()` callbacks. See
[guides/actions-async](../guides/actions-async.md).

## Verb-to-shape cheat sheet

| Variant                  | `verb`                              | `async`     | `searchable` | `invoke` returns                                        |
| ------------------------ | ----------------------------------- | ----------- | ------------ | ------------------------------------------------------- |
| `DefaultAction`          | `create`/`update`/`delete`/`lookup` | unset/false | n/a          | The resource (any shape).                               |
| `ListAction`             | `list`                              | unset/false | unset/false  | `PaginatedResponse`.                                    |
| `SearchListAction`       | `list`                              | unset/false | `true`       | `PaginatedResponse`.                                    |
| `CreateListOptionAction` | `create-option`                     | unset/false | n/a          | `DropdownOption`.                                       |
| `AsyncAction`            | any of the default verbs            | `true`      | n/a          | `{ expiresAt?, treatExpiryAsSuccess? }` or `undefined`. |
