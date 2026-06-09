---
title: Fields Reference
slug: reference/fields
summary: Every InputField variant accepted on actions, triggers, and authentication.
category: reference
---

# Fields Reference

Fields define the form a user sees in the workflow editor. They appear
on `authentication.fields`, `action.call.fields`, `trigger.poll.fields`,
and inside a dynamic-fields function.

```typescript
import type { InputField, InputFields } from '@stepper-io/core';

export type InputField =
  | BaseInputFieldSingleValue // scalar primitives
  | BaseInputFieldMultipleValue // (rarely used — see notes)
  | DropdownInputFieldSingleValue // single-select dropdown
  | DropdownInputFieldMultipleValue // multi-select dropdown
  | ObjectInputField // key/value pairs
  | EmbeddedInputField // app-rendered HTML with selection
  | MessageField // display-only informational text
  | ErrorField // display-only error text
  | HTMLInputField // display-only HTML
  | MarkdownInputField; // display-only markdown
```

## Shared base

Every input field carries these properties (they're spread across the
variant types but always available):

```typescript
interface BaseInputField {
  key: string;
  required: boolean;
  label: string;
  helpText?: string;
  instructions?: string;
  example?: string | { [key: string]: any };
  inputType?: string;
  dependencies?: string[];
  hidden?: boolean;
  multiple?: boolean;
}
```

| Property       | Notes                                                                                                                                                 |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `key`          | snake_case identifier. Becomes the key on `context.input`.                                                                                            |
| `required`     | Must be explicitly set on every field.                                                                                                                |
| `label`        | Form label in the editor.                                                                                                                             |
| `helpText`     | Short hint shown under the field. One sentence.                                                                                                       |
| `instructions` | Longer instructional copy (markdown supported). Use for "how to find this value" prose.                                                               |
| `example`      | Placeholder shown to the user.                                                                                                                        |
| `inputType`    | Sub-type hint for the renderer. Notable value: `'json'` on a `text` field renders a JSON editor.                                                      |
| `dependencies` | Other field keys this field reads from. The editor clears and refetches this field whenever any dependency changes.                                   |
| `hidden`       | When `true`, the field still exists but is not shown. Combine with dynamic-fields functions to conditionally reveal fields.                           |
| `multiple`     | `true` is supported on `dropdown` only (and exists in the types for primitives but is not platform-supported — use comma-separated `string` instead). |

## Scalar primitives

```typescript
import type { InputField } from '@stepper-io/core';

const stringField: InputField = {
  key: 'name',
  type: 'string',
  required: true,
  label: 'Name',
};
const textField: InputField = {
  key: 'body',
  type: 'text',
  required: false,
  label: 'Body',
};
const numberField: InputField = {
  key: 'amount',
  type: 'number',
  required: true,
  label: 'Amount',
};
const integerField: InputField = {
  key: 'count',
  type: 'integer',
  required: true,
  label: 'Count',
};
const booleanField: InputField = {
  key: 'active',
  type: 'boolean',
  required: false,
  label: 'Active',
  default: 'true',
};
const datetimeField: InputField = {
  key: 'due_at',
  type: 'datetime',
  required: false,
  label: 'Due at',
};
const passwordField: InputField = {
  key: 'api_key',
  type: 'password',
  required: true,
  label: 'API Key',
};
```

| Type       | Use for                                                               |
| ---------- | --------------------------------------------------------------------- |
| `string`   | Single-line text (names, titles, emails, URLs).                       |
| `text`     | Multi-line text (descriptions, notes, JSON when `inputType: 'json'`). |
| `number`   | Decimals, amounts, scores.                                            |
| `integer`  | Counts, page numbers, IDs that are _not_ references.                  |
| `boolean`  | Toggles.                                                              |
| `datetime` | Dates and timestamps. Never use `string` for these.                   |
| `password` | Secrets — masked in the UI.                                           |

`default` on scalars is always a string (e.g. `'true'` for booleans —
the platform parses it).

**Runtime values.** What arrives on `context.input` at runtime is the
parsed, native value — not the config string above:

| Field type                   | `context.input` value               |
| ---------------------------- | ----------------------------------- |
| `string` / `text` / `password` | JS `string`                       |
| `number` / `integer`         | JS `number`                         |
| `boolean`                    | JS `boolean`                        |
| `datetime`                   | ISO 8601 `string`                   |
| `dropdown`                   | the selected option's `id` (string) |

So a `number` field's value is a number — no `Number(...)` cast needed —
and a `boolean` is a real boolean, even though its `default` was the
string `'true'`.

## Dropdown — single value

```typescript
import type { InputField } from '@stepper-io/core';

const dropdown: InputField = {
  key: 'priority',
  type: 'dropdown',
  required: false,
  label: 'Priority',
  searchable: false,
  options: [
    { id: 'urgent', label: 'Urgent' },
    { id: 'normal', label: 'Normal' },
  ],
  default: { id: 'normal', label: 'Normal' },
};
```

| Property      | Notes                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------- |
| `options`     | Either a static `DropdownOption[]` or a `DynamicList` function returning `PaginatedResponse`.                       |
| `searchable`  | Renders a search box. The option getter MUST read `context.input.search`.                                           |
| `customLabel` | Optional label override applied to the resolved option.                                                             |
| `create`      | `{ action: 'create_label' }` — links the dropdown to a `create-option` action so users can create new items inline. |
| `default`     | A `DropdownOption` (object), not a string.                                                                          |

At runtime, `context.input[key]` is the raw `id` value (string or number),
not the full option object.

## Dropdown — multiple values

```typescript
import type { InputField } from '@stepper-io/core';

const multi: InputField = {
  key: 'labels',
  type: 'dropdown',
  multiple: true,
  required: false,
  label: 'Labels',
  options: [
    { id: 'a', label: 'A' },
    { id: 'b', label: 'B' },
  ],
};
```

At runtime, `context.input.labels` is an array of IDs.

## Object

```typescript
import type { InputField } from '@stepper-io/core';

const metadata: InputField = {
  key: 'metadata',
  type: 'object',
  required: false,
  label: 'Metadata',
  allowAny: true,
  fields: [{ key: 'source', type: 'string', required: false, label: 'Source' }],
};
```

For key/value structured data. `fields` declares known sub-fields;
`allowAny: true` lets the user add additional ad-hoc keys.

## Embedded

```typescript
import type { InputField } from '@stepper-io/core';

const embedded: InputField = {
  key: 'template',
  type: 'embedded',
  required: true,
  label: 'Template',
  html: (context) =>
    `<iframe src="https://example.com/picker?token=${context.auth.access_token}"></iframe>`,
  create: { action: 'create_template' },
};
```

Renders custom HTML (often an iframe from the upstream service) that
posts a selection back to Stepper. Used for rich pickers the platform
can't render natively.

## Display-only fields

These render content; they don't collect input.

```typescript
import type { InputField } from '@stepper-io/core';

const message: InputField = {
  key: 'note',
  type: 'message',
  required: false,
  label: 'Note',
  message: 'Webhooks deliver within 5 seconds.',
  copyText: 'optional-copy-button-value',
};

const error: InputField = {
  key: 'warn',
  type: 'error',
  required: false,
  label: 'Heads up',
  message: 'Your token is read-only.',
};

const html: InputField = {
  key: 'banner',
  type: 'html',
  required: false,
  label: '',
  value: '<p>Inline HTML</p>',
};

const markdown: InputField = {
  key: 'guide',
  type: 'markdown',
  required: false,
  label: '',
  value: '## Help\nFollow the steps above.',
};
```

## Dynamic fields

`InputFields` is a mixed array — each entry is either an `InputField`
or a function that returns one or more fields based on context.

```typescript
import type { InputFields } from '@stepper-io/core';

const fields: InputFields = [
  {
    key: 'pipeline',
    type: 'dropdown',
    required: true,
    label: 'Pipeline',
    options: [{ id: 'sales', label: 'Sales' }],
  },
  (context) => [
    {
      key: 'stage',
      type: 'dropdown',
      required: true,
      label: 'Stage',
      hidden: !context.input.pipeline,
      dependencies: ['pipeline'],
      options: [{ id: 's1', label: 'Stage 1' }],
    },
  ],
];
```

Always return every potentially-visible field and toggle `hidden` —
fields removed from the array disappear from inspections by tools and
generators that walk the schema.

## `DropdownOption`

```typescript
import type { DropdownOption } from '@stepper-io/core';

const option: DropdownOption = {
  id: 'opt_123',
  label: 'Acme widget',
  value: { meta: 'optional extra payload' },
};
```

`id` and `label` are required. `value` (optional) is an arbitrary object
made available alongside the selection (used by some integrations to
pass per-option metadata to subsequent fields).

## `PaginatedResponse`

The shape every option getter, list action, and trigger poll returns.
See [guides/pagination](../guides/pagination.md).

```typescript
import type { PaginatedResponse } from '@stepper-io/core';

const page: PaginatedResponse = {
  items: [{ id: '1', label: 'One' }],
  hasMore: false,
  nextCursor: null,
};
```
