---
title: Publishing
slug: guides/publishing
summary: Promote a ready draft so it becomes the live version workflows use.
category: publishing
---

# Publishing

How a draft version becomes a live, installable app.

## When to use

Once a version is built and tested against the
[test surface](./testing.md), and you're ready for workflows to use it.

## Promote the draft

A version stays in **draft** while you iterate (see
[the build loop](./testing.md#the-build-loop)). When it's ready, promote
it:

**MCP:**

```
apps_promote
```

**CLI:**

```sh
stpr-apps promote
```

**Promoting is the going-live step.** The promoted version immediately
becomes the live version workflows use — there are no further review,
listing, or install steps. Workflows that reference the app pick up the
promoted version.

## After going live

- **Iterating further on the same version is blocked.** Pushing the
  number that is currently live is rejected with `LIVE_VERSION_OVERWRITE`,
  so you can't accidentally overwrite a live bundle.
- **To ship a breaking change**, bump `version` to the next integer and
  build that new version as a fresh draft — then promote it when ready.
  See [App structure → Requirements](./app-structure.md#requirements).

## Common mistakes

- Bumping `version` before promoting. Bump only to start a new version
  for a breaking change to an already-live version — not to publish the
  draft you're working on.
