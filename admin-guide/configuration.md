---
title: Configuration
audience: admin
---

# Configuration

Global configuration knobs.

## Orchestrator worker

The orchestrator carries out VM, storage, content and network work. This is the same in Muxon Core and Muxon Enterprise.

| Setting | Default | Effect |
|---|---|---|
| `muxon.worker.enabled` | `true` | Set to `false` on an instance that should only accept requests. At least one orchestrator must keep it `true`, or work stays queued. |

As an environment variable, use `MUXON_WORKER_ENABLED`.

The older setting `muxon.enterprise.enabled` is no longer used. If it is still in your configuration, you can remove it.

## Cover
- Config file/env layout
- Secrets management
- Feature flags and edition toggles
- Environment-specific settings (dev/stage/prod)
