---
title: Monitoring and Logging
audience: admin
---

# Monitoring and Logging

Observe platform health and audit trails.

## Cover
- Metrics endpoints and dashboards
- Alerts for control plane and providers
- Log aggregation and correlation
- Audit logging coverage

## Is Muxon itself running

**Platform > Servers** in the system portal lists each server with its copies of the Muxon services, their version
and their last report. A copy is missing when it has not reported for a minute. With
[three servers](high-availability.md), the page says whether Muxon can lose a server right now, and a copy that is
missing for two minutes raises the critical alert *A server or copy is missing*. API clients get the same from
`GET /api/v1/system/instances`, which needs the permission `system:settings`.
