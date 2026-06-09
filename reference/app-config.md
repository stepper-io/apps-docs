---
title: App Config Reference
slug: reference/app-config
summary: Every property on the StepperApp object.
category: reference
---

# App Config Reference

Every property on the `StepperApp` object you export from `src/index.ts`.

```typescript
import type { StepperApp } from '@stepper-io/core';

export interface StepperApp {
  key: string;
  name: string;
  icon: string;
  url: string;
  description: string;
  version: number;
  platformVersion: string;
  authentication: Authentication;
  actions: Action[] | ((context: Context) => Promise<Action[]> | Action[]);
  triggers: Trigger[] | ((context: Context) => Promise<Trigger[]> | Trigger[]);
  requestMiddleware?: RequestMiddleware;
  parameterDependencies?: AppDependenciesMap;
}
```

## Properties

| Property                | Type                              | Required | Notes                                                                                                                                                                                                 |
| ----------------------- | --------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `key`                   | `string`                          | ✓        | URL-safe slug. Must match `/^[a-z0-9][a-z0-9-]*$/`. Used as the app's identifier across the platform. Must equal the `name` field in `package.json`.                                                  |
| `name`                  | `string`                          | ✓        | Human-readable name displayed in the editor.                                                                                                                                                          |
| `icon`                  | `string`                          | ✓        | Public URL to a square icon (64×64 recommended).                                                                                                                                                      |
| `url`                   | `string`                          | ✓        | Public homepage for the underlying product.                                                                                                                                                           |
| `description`           | `string`                          | ✓        | One-paragraph description used in app listings.                                                                                                                                                       |
| `version`               | `number`                          | ✓        | Monotonically increasing integer. A version stays in **draft** until you promote it. While a version is in draft, push iterations under the **same** number — each push updates it in place. Bump to the next number only to start a new version for **breaking changes** once the current version is live. See [guides/testing](../guides/testing.md#the-build-loop).                                  |
| `platformVersion`       | `string`                          | ✓        | Stepper platform version your app targets. Use `'1.0.0'`.                                                                                                                                             |
| `authentication`        | `Authentication`                  | ✓        | The auth block. See [reference/authentication](./authentication.md).                                                                                                                                  |
| `actions`               | `Action[] \| (ctx) => Action[]`   | ✓        | Either a static array or a function that returns one (use the function form if which actions are available depends on the connection, e.g. licensed features). See [reference/actions](./actions.md). |
| `triggers`              | `Trigger[] \| (ctx) => Trigger[]` | ✓        | Same shape as `actions`. May be empty. See [reference/triggers](./triggers.md).                                                                                                                       |
| `requestMiddleware`     | `RequestMiddleware`               |          | Hooks that run before/after every HTTP request made through `context.api`. Useful for injecting headers or rewriting base URLs.                                                                       |
| `parameterDependencies` | `AppDependenciesMap`              |          | Compile-time map describing which fields depend on others. Normally inferred — only set this if you need to override the platform's analysis.                                                         |

## Complete minimal example

```typescript
import type { StepperApp } from '@stepper-io/core';

const app: StepperApp = {
  key: 'acme',
  name: 'Acme',
  description: 'Acme CRM integration.',
  version: 1,
  platformVersion: '1.0.0',
  icon: 'https://example.com/icon.png',
  url: 'https://acme.example.com/',
  authentication: {
    type: 'none',
    test: async () => ({ ok: true }),
  },
  actions: [],
  triggers: [],
};

export default app;
```

## RequestMiddleware

```typescript
import type { RequestMiddleware } from '@stepper-io/core';

const middleware: RequestMiddleware = {
  before: (request, context) => {
    request.setHeader('X-App-Version', String(context.app.version));
  },
  after: async (response) => {
    // Optionally transform the response.
    return response;
  },
  disableDefaultErrorHandling: false,
};
```

`before` mutates a `FlowRequestConfiguration` (`setBaseURI`,
`setHeader`); `after` receives the `Response` and may return a
replacement (sync or async). Setting `disableDefaultErrorHandling: true`
opts out of Stepper's automatic 4xx/5xx error mapping.

## AppDependenciesMap

```typescript
import type { AppDependenciesMap } from '@stepper-io/core';

const deps: AppDependenciesMap = {
  actions: {
    create_contact: {
      dependencies: ['list_id'],
      hasLimitations: false,
      limitations: [],
      hasDynamicFields: true,
    },
  },
  triggers: {},
};
```

Almost never set by hand — the bundler infers it from your action/trigger
field definitions.
