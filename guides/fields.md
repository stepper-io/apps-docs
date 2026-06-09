---
title: Field Types
slug: guides/fields
summary: Field types for action and trigger inputs.
category: fields
---

# Field Types

All available field types for action and trigger fields in Stepper apps.

## When to Use

Every action and trigger defines fields that users fill in. Choose the correct field type based on the data expected.

For the `InputField` base and scalar type definitions, see
[reference/fields — Shared base](../reference/fields.md#shared-base). The
patterns below show how to use them.

## Field Type Reference

| Type       | Description                  | Use For                                                                   |
| ---------- | ---------------------------- | ------------------------------------------------------------------------- |
| `string`   | Single-line text input       | Names, titles, short text, URLs, emails                                   |
| `text`     | Multi-line text area         | Descriptions, notes, markdown content, JSON input                         |
| `number`   | Numeric input                | Quantities, amounts, scores                                               |
| `integer`  | Integer input                | Counts, page numbers                                                      |
| `boolean`  | Checkbox/toggle              | True/false flags                                                          |
| `datetime` | Date/time picker             | Dates, timestamps                                                         |
| `password` | Masked input                 | API keys, secrets, tokens                                                 |
| `dropdown` | Selection from options       | IDs, categories, statuses (see [fields-dropdowns](./fields-dropdowns.md)) |
| `object`   | Key-value pairs              | Custom metadata, arbitrary objects                                        |
| `html`     | Rendered HTML content        | Read-only HTML display                                                    |
| `markdown` | Rendered markdown content    | Read-only markdown display                                                |
| `embedded` | Embedded HTML with selection | Complex interactive selection                                             |
| `message`  | Read-only info message       | Instructions, warnings                                                    |
| `error`    | Read-only error message      | Error display                                                             |

## Common Field Patterns

### Simple string field

```typescript
{
  key: 'name',
  type: 'string',
  required: true,
  label: 'Name',
  helpText: 'The name of the resource.',
}
```

### Multi-line text

```typescript
{
  key: 'description',
  type: 'text',
  required: false,
  label: 'Description',
  helpText: 'A description in markdown format.',
}
```

### Boolean field

```typescript
{
  key: 'is_active',
  type: 'boolean',
  required: false,
  label: 'Active',
  default: 'true',
}
```

### Password field (for secrets)

```typescript
{
  key: 'api_key',
  type: 'password',
  required: true,
  label: 'API Key',
}
```

### Multiple values (comma-separated)

For multi-value text input, use a single `type: 'string'` field whose `helpText` makes the comma-separated format explicit, and parse the value in `invoke`:

```typescript
{
  key: 'tags',
  type: 'string',
  required: false,
  label: 'Tags',
  helpText: 'Comma-separated list of tags. Example: red, urgent, customer',
}

// In invoke
if (context.input.tags) {
  body.tags = context.input.tags
    .split(',')
    .map((t: string) => t.trim())
    .filter(Boolean);
}
```

Do **not** use `type: 'string'` with `multiple: true` — the platform does not support array-style text inputs. For multi-select from a known set of options, use `type: 'dropdown'` with `multiple: true` — see [fields-dropdowns](./fields-dropdowns.md).

### Hidden field

```typescript
{
  key: 'internal_id',
  type: 'string',
  required: false,
  label: 'Internal ID',
  hidden: true,
}
```

### Always expose known dynamic fields

When an action or trigger uses dynamic fields (a function returning fields), **always return all known fields** and use the `hidden` property to control visibility.

```typescript
// WRONG: Conditionally returning fields hides them from AI
context => {
  if (!context.input.pipeline) return [];
  return [
    { key: 'stage', type: 'dropdown', /* ... */ },
  ];
},

// CORRECT: Always return the field, use hidden to control visibility
context => {
  return [
    {
      key: 'stage',
      label: 'Stage',
      type: 'dropdown',
      required: true,
      hidden: !context.input.pipeline,
      dependencies: ['pipeline'],
      options: async context => getStages(context, context.input.pipeline),
    },
  ];
},
```

### Dependent field

```typescript
{
  key: 'status',
  type: 'dropdown',
  required: false,
  label: 'Status',
  dependencies: ['team_id'],  // Clears and refetches when team_id changes
  options: async context => getStatuses(context, context.input.team_id),
}
```

## JSON Input Pattern

For fields that accept JSON data, use `type: 'text'` with `inputType: 'json'` (NOT `type: 'json'` — doesn't exist):

```typescript
{
  key: 'metadata',
  type: 'text',
  inputType: 'json',
  required: false,
  label: 'Metadata',
  helpText: 'JSON object. Example: {"key": "value"}',
}

// In invoke — the value is a JSON string, parse with error handling
if (context.input.metadata) {
  try {
    metadata = JSON.parse(context.input.metadata);
  } catch {
    throw new Error('Invalid JSON format for metadata.');
  }
}
```

## Optional Field Handling

```typescript
// CORRECT: AND operator
if (name !== undefined && name !== null && name !== '') {
  body.name = name;
}

// WRONG: OR operator (ALWAYS true!)
// if (optionalField !== undefined || optionalField !== null) { ... }

// Simple truthiness (excludes 0, false, '')
if (optionalField) {
  body.optionalField = optionalField;
}
```

Be careful with number fields (0 is falsy but valid) and boolean fields (false is falsy but valid). Use explicit checks for these types.

## Key Rules

1. **Prefer `dropdown` for ID fields** — when a field holds the ID of another resource, a dropdown lets the user pick by name rather than paste a raw ID (see [fields-dropdowns](./fields-dropdowns.md))
2. **There is no `json` type** — use `type: 'text'` with `inputType: 'json'`
3. **JSON input fields MUST use `type: 'text'` with `inputType: 'json'`** — never `type: 'object'`
4. **Date/datetime/timestamp fields MUST use `type: 'datetime'`** — never `type: 'string'`
5. **`required: true/false`** must be explicitly set
6. **`multiple: true` is only supported on `dropdown` fields**
7. **`dependencies`** array specifies fields that must have values before this field loads
