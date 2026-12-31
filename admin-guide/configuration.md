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
| `muxon.worker.vm-concurrency` | `12` | How many VM jobs one orchestrator carries out at the same time. |
| `muxon.worker.creates-per-node` | `4` | How many VMs are built on one hypervisor node at the same time, by all orchestrators together. |
| `muxon.worker.claim-timeout-seconds` | `120` | When an orchestrator dies, another takes its jobs over after this time. |
| `muxon.worker.shutdown-grace-seconds` | `60` | How long an orchestrator that is stopped waits for the jobs it is carrying out. Give the container a little more time than this to stop. |

As environment variables, use for example `MUXON_WORKER_ENABLED` and `MUXON_WORKER_VMCONCURRENCY`.

`muxon.worker.claim-timeout-seconds` replaces `muxon.worker.stall-threshold-minutes`, which no longer has an effect.

The older setting `muxon.enterprise.enabled` is no longer used. If it is still in your configuration, you can remove it.

## Run several copies

You can run several copies of `core-services`, `nexus-services`, `orchestrator`, `console-proxy` and `web`. They share the work, and when one stops the others go on. Running several copies on one server does not protect you from the loss of that server or of its database.

All copies need:

- **The same PostgreSQL database.** Connect to the server itself. A connection pooler such as PgBouncer must run in session mode, because role changes are announced to the other copies with PostgreSQL notifications.
- **The same `/var/lib/muxon` folder**, for `core-services` (or `nexus-services`) and `orchestrator`. On several servers, use shared storage such as NFS. Uploads in progress are kept in `/var/lib/muxon/uploads`. To keep them elsewhere, set `muxon.content-libraries.upload-staging-path` to another shared folder.
- **The same configuration and passphrase.**

Put a load balancer in front of `web`, `core-services` and `console-proxy`. Any copy can answer any request, so sessions need not stick to a copy. Send requests only to copies that are ready:

| Service | Readiness check |
|---|---|
| `core-services`, `nexus-services` | `GET /actuator/health/readiness` on port 8080 |
| `console-proxy` | `GET /actuator/health/readiness` on port 8082 |
| `orchestrator` | The gRPC health service on port 9090 |

`core-services` finds the orchestrators through one DNS name that returns the addresses of all copies. Set `spring.grpc.client.channels.orchestrator.address` to `dns:///<name>:9090`. The Compose installation does this already.

### What happens when a copy stops

| Situation | What you notice |
|---|---|
| An orchestrator is stopped | It finishes the jobs it is carrying out for up to 60 seconds. The others start the rest at once. |
| An orchestrator dies | Its jobs go on in another one after about 2 minutes. A VM that was being built is finished, not built twice. |
| A copy of `core-services` stops or dies | Requests go to the others. The console continues uploads by itself. |
| A copy of `console-proxy` stops or dies | VM consoles that were open through it close. Open them again. |
| The database is away | The services report that they are not ready, and go on by themselves when it is back. |

Several copies are not supported with the Kafka queue (`muxon.queue.backend=kafka`).

## Cover
- Config file/env layout
- Secrets management
- Feature flags and edition toggles
- Environment-specific settings (dev/stage/prod)
