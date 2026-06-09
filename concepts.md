---
title: Concepts
slug: concepts
summary: The moving parts of a Stepper app — app, connection, action, trigger, field, context.
category: overview
---

# Concepts

A Stepper app is a small TypeScript module that describes how Stepper talks
to a third-party service. You export a single `StepperApp` object; the
platform reads it to know what users can authenticate, what they can do,
and what events they can react to.

You only ever author the **config** — a typed description of the app.
Stepper handles the surrounding plumbing (running your handlers,
delivering webhook events, refreshing OAuth tokens, surfacing fields in
the workflow editor, and so on).

There are six terms you need to know.

## App

The `StepperApp` object. Top-level metadata (`key`, `name`, `icon`,
`description`, `version`) plus three things you assemble: an
**`authentication`** block, an **`actions`** array, and a **`triggers`**
array.

```typescript
import type { StepperApp } from '@stepper-io/core';

const app: StepperApp = {
  key: 'acme',
  name: 'Acme',
  description: 'Acme CRM integration.',
  version: 1,
  platformVersion: '1.0.0',
  icon: 'https://example.com/acme.png',
  url: 'https://acme.example.com/',
  authentication: {
    /* … */
  },
  actions: [
    /* … */
  ],
  triggers: [
    /* … */
  ],
};

export default app;
```

See [reference/app-config](./reference/app-config.md) for every property.

## Version

Every push targets a single `version` (an integer). A version is either a
**draft** or **live**:

- Pushing creates or updates a **draft** version. You iterate by pushing
  repeatedly under the **same** number — the test surface always serves your
  latest bundle.
- **Promoting** a draft makes it the **live** version — the one workflows
  actually run.

You only move to the next number to ship a **breaking change** to a version
that's already live. Don't bump to iterate on a draft.

See [guides/testing](./guides/testing.md#the-build-loop) for the build loop.

## Connection

A **connection** is one end-user's credentials for your app. When a user
adds the app to their Stepper account they fill in your authentication
fields (an API key, an OAuth account, etc.) and Stepper stores the result
as a connection. Every action and trigger invocation runs against a
specific connection — its credentials arrive on `context.auth`.

You don't manage connections directly; you declare _what_ the
authentication looks like and Stepper handles storage, refresh, and
selection.

See [guides/authentication-bearer](./guides/authentication-bearer.md) and
[guides/authentication-oauth2](./guides/authentication-oauth2.md).

## Action

An **action** is something a workflow can _do_ — create a contact, send a
message, look up a record. Every action declares:

- A **verb** (`create`, `update`, `delete`, `lookup`, `list`) that tells
  Stepper how to categorise it.
- A set of **fields** the user fills in (rendered as a form in the editor).
- An **`invoke`** function that runs at execution time, receives the
  user's field values on `context.input`, and returns the result.

```typescript
import type { Action } from '@stepper-io/core';

const createContact: Action = {
  key: 'create_contact',
  name: 'Create Contact',
  description: 'Create a contact in Acme.',
  verb: 'create',
  call: {
    fields: [
      /* … */
    ],
    invoke: async (context) => {
      // do work, return result
    },
  },
};
```

See [reference/actions](./reference/actions.md) for every variant.

## Trigger

A **trigger** is something that _starts_ a workflow. Three shapes:

- **Polling** — Stepper calls your `poll` function on a schedule. You
  return a list of items; new ones (by `id`) start a workflow run.
- **Webhook** — your app subscribes to an upstream webhook on connect
  and unsubscribes on disconnect. Stepper delivers the incoming payload
  to your `handleWebhook` function.
- **Manual** — the user starts the workflow themselves with a button.

Polling and webhook triggers always also declare a `poll` block — used
to fetch sample data for the workflow editor, even when the live runtime
relies on webhooks.

See [reference/triggers](./reference/triggers.md).

## Field

A **field** is a typed input slot on an action or trigger. Fields define
the form the user sees in the editor; their values arrive on
`context.input` at runtime.

Field types include scalars (`string`, `number`, `boolean`, `datetime`,
`password`, …), `dropdown` (static options or a function that fetches
them from the API), `object` (key/value pairs), and several
display-only types (`message`, `markdown`, `html`).

See [reference/fields](./reference/fields.md) and
[guides/fields-dropdowns](./guides/fields-dropdowns.md).

## Context

Every handler — `authentication.test`, `action.call.invoke`,
`trigger.poll.invoke`, `trigger.handleWebhook`, and option getters —
receives a single `context` argument. It holds:

- `context.input` — the field values the user supplied (and, for
  webhooks, the parsed `webhookPayload`).
- `context.auth` — the credentials Stepper has for this connection
  (e.g. `context.auth.api_key`, `context.auth.access_token`).
- `context.env` — your app's environment variables (set via the CLI /
  MCP, not the Stepper UI — see
  [guides/environment-variables](./guides/environment-variables.md)).
- `context.api` — a helper bundle: an HTTP client (`get`, `post`,
  `patch`, `put`, `delete`, `request`), a key/value store (`kv`),
  callback URLs for async actions, file storage, and a typed
  `error.*` surface for signalling auth/rate-limit/not-found failures
  to the runtime.
- `context.logger` — optional structured logger.

See [reference/context](./reference/context.md).

## Glossary

| Term                 | What it is                                                                     | Reference                                        |
| -------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------ |
| App (`StepperApp`)   | The whole config object you export.                                            | [app-config](./reference/app-config.md)          |
| Authentication       | How users connect their account; produces a connection.                        | [authentication](./reference/authentication.md)  |
| Connection           | One user's stored credentials for the app.                                     | [authentication](./reference/authentication.md)  |
| Action               | Something a workflow can invoke.                                               | [actions](./reference/actions.md)                |
| Trigger              | Something that starts a workflow.                                              | [triggers](./reference/triggers.md)              |
| Field (`InputField`) | Typed input slot on an action or trigger.                                      | [fields](./reference/fields.md)                  |
| Context              | The argument every handler receives.                                           | [context](./reference/context.md)                |
| Option getter        | An async function returning `PaginatedResponse` for a dynamic dropdown.        | [fields-dropdowns](./guides/fields-dropdowns.md) |
| `PaginatedResponse`  | `{ items, hasMore?, nextCursor }` — the shape lists and option getters return. | [pagination](./guides/pagination.md)             |

## Where to go next

- New to Stepper apps → [guides/app-structure](./guides/app-structure.md)
- Authenticating against an API → [guides/authentication-bearer](./guides/authentication-bearer.md) (or [oauth2](./guides/authentication-oauth2.md))
- Adding an action → [guides/actions](./guides/actions.md)
- Adding a trigger → [guides/triggers-polling](./guides/triggers-polling.md) / [triggers-webhook](./guides/triggers-webhook.md)
- Testing your app → [guides/testing](./guides/testing.md)
