---
title: Stepper App Authoring Guide
slug: index
summary: Index of authoring docs for Stepper apps. Start with concepts.
category: overview
---

# Stepper App Authoring Guide

Docs for authoring a Stepper app — the typed config object that
describes how Stepper talks to a third-party service. You export a
`StepperApp` from `src/index.ts` and the platform handles the rest.

## Start here

1. [Getting started](./guides/getting-started.md) — install the `stpr-apps` CLI, log in, and scaffold your first app.
2. [Concepts](./concepts.md) — what an app is and the moving parts you'll author (app, connection, action, trigger, field, context).
3. [App structure](./guides/app-structure.md) — directory layout, naming conventions, `index.ts` template.
4. [Testing](./guides/testing.md) — the [build loop](./guides/testing.md#the-build-loop): push, connect, test, iterate on one draft version, then promote.
5. [Publishing](./guides/publishing.md) — promote a ready draft so it becomes the live version workflows use.

## Guides

Task-shaped walkthroughs for the common path.

### Authentication

- [Bearer / API key](./guides/authentication-bearer.md)
- [OAuth2](./guides/authentication-oauth2.md)

### Actions

- [Actions overview](./guides/actions.md) — verbs, fields, invoke, list, create-option
- [Async actions](./guides/actions-async.md) — long-running jobs and timers

### Triggers

- [Polling triggers](./guides/triggers-polling.md)
- [Webhook triggers](./guides/triggers-webhook.md)

### Fields

- [Fields](./guides/fields.md) — common patterns
- [Dynamic dropdowns](./guides/fields-dropdowns.md)

### API client

- [Manual REST client](./guides/api-client-manual.md)
- [openapi-fetch typed client](./guides/api-client-openapi-fetch.md)

### Patterns

- [Pagination](./guides/pagination.md)
- [Environment variables](./guides/environment-variables.md) — per-app config read from `context.env`
- [Testing](./guides/testing.md)
- [Publishing](./guides/publishing.md) — promote a draft to live

## Reference

Exhaustive reference for every variant in the config surface. Snippets
in this section are kept type-accurate so they can be smoke-tested
against `@stepper-io/core`.

- [App config](./reference/app-config.md) — every `StepperApp` property
- [Authentication](./reference/authentication.md) — bearer, oauth2, basic, custom, none
- [Fields](./reference/fields.md) — every `InputField` variant
- [Actions](./reference/actions.md) — every `Action` variant
- [Triggers](./reference/triggers.md) — polling, webhook, manual
- [Context](./reference/context.md) — what handlers receive (`input`, `auth`, `env`, `api`, `logger`)
