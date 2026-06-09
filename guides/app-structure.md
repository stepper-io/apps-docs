---
title: App Structure
slug: guides/app-structure
summary: Directory layout, naming conventions, and the StepperApp entry point.
category: structure
---

# App Structure

How to organise a Stepper app's files, package.json, naming
conventions, and exports.

## When to use

Every Stepper app follows this structure. This is the starting point for
any new app.

## Directory layout

```
my-app/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts          # Exports StepperApp as default
│   ├── types.d.ts        # OpenAPI types (only if available)
│   ├── auth.ts           # Authentication config (optional split from index.ts)
│   ├── api.ts            # API client helpers and option getter functions
│   ├── actions/
│   │   ├── index.ts      # Exports all actions
│   │   └── *.ts          # Individual actions
│   └── triggers/
│       ├── index.ts      # Exports all triggers
│       └── *.ts          # Individual triggers
```

`stpr-apps init <key>` generates a starter skeleton in `<cwd>/<key>/` with
a single placeholder action.

## Naming conventions

- **App key**: URL-safe slug (e.g., `activecampaign`, `mailerlite`,
  `google-sheets`). Must match `/^[a-z0-9][a-z0-9-]*$/`.
- **package.json `name`**: same as the app key — the CLI auto-detects it.
- **Action files**: camelCase matching the action key (e.g.,
  `createContact.ts` for key `create_contact`).
- **Trigger files**: camelCase matching the trigger key (e.g.,
  `newContact.ts` for key `new_contact`).
- **Action/trigger keys**: snake_case (e.g., `create_contact`,
  `new_contact`).

## package.json template

```json
{
  "name": "{app-slug}",
  "version": "1.0.0",
  "type": "module",
  "description": "{App Name} for Stepper",
  "scripts": {
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@stepper-io/core": "^1.0.0"
  },
  "devDependencies": {
    "typescript": "^5.8.0"
  }
}
```

Add `"openapi-fetch": "^0.9.0"` to dependencies if you're using OpenAPI
types.

## Requirements

- The main entry exports `StepperApp` as default.
- The `version` number in `StepperApp` is an incrementing integer
  (1, 2, 3...). A new app starts at `version: 1`.
- A version stays in **draft** until you promote it. **While you build and
  iterate, keep the same `version` number** — every push updates the draft
  in place, and the test surface always reads the most recently pushed
  bundle. Don't bump the version just to make another change.
- Bump `version` to the next number **only** to start a new version for a
  **breaking change** once the current version is already live. See
  [guides/testing](./testing.md#the-build-loop) for the full loop and
  [guides/publishing](./publishing.md) for how a draft goes live.

## index.ts template

```typescript
import type { StepperApp } from '@stepper-io/core';
import { triggers } from './triggers';
import { actions } from './actions';

const app: StepperApp = {
  key: '{app-slug}',
  name: '{App Name}',
  description: '{Brief description of the app}',
  version: 1,
  platformVersion: '1.0.0',
  icon: 'https://example.com/icon.png',
  url: 'https://www.{app-domain}.com/',
  authentication: {
    // See guides/authentication-bearer or guides/authentication-oauth2
  },
  triggers,
  actions,
};

export default app;
```

See [reference/app-config](../reference/app-config.md) for every
property on `StepperApp`.

## actions/index.ts template

```typescript
import { createContact } from './createContact';
import { findContact } from './findContact';

export const actions = [createContact, findContact];
```

## triggers/index.ts template

```typescript
import { newContact } from './newContact';

export const triggers = [newContact];
```

## Common mistakes

- Bumping `version` to iterate on a draft. Don't — reuse the same number
  while building; each push updates the draft in place. Only bump to start
  a new version for a breaking change once the current version is live.
- Treating action keys as camelCase (they're snake_case; the file name
  is camelCase).
