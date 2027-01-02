---
title: API and Extensibility
audience: public
---

# API and Extensibility

Summarize the API surface and integration hooks.

## Cover
- REST + OpenAPI location, versioning, and stability
- HATEOAS links: how clients discover allowed actions
- Webhooks/notifications (if applicable)
- Idempotency, pagination, filtering patterns
- SDK/CLI pointers and examples stub

## Plugins

A plugin is a separate program that adds an API, pages, permissions, checks of requests or kinds of resources.
Administrators [switch plugins on](../admin-guide/plugins.md). The guide for authors is `dev-docs/plugins.md` in the
`muxon-core` repository.
