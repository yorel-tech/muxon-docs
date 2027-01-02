---
title: Billing with a Plugin
audience: admin
---

# Billing with a Plugin

> Available in Muxon Enterprise (Nexus).

Muxon does not send invoices or take money. It gives a billing [plugin](plugins.md), or your own billing system,
what it needs: records of usage, and a say about requests.

## Usage records

Muxon records which VM and floating IP existed, with which size, from when to when. A VM gets a new record when its
vCPUs, memory, disks, devices or power state change, so the records of a VM do not overlap.

| Field of a VM record | Meaning |
|---|---|
| `cpus`, `memoryMb` | The size in that time |
| `storageMbByClass` | Disk space per storage class |
| `devicesByType` | Devices, such as GPUs |
| `running` | Whether it was powered on or suspended |

Network traffic and load are not recorded.

Read the records with `GET /api/v1/usage-records?from=...&to=...` (all tenants) or
`GET /api/v1/tenants/{tenantId}/usage-records`. The range is at most 366 days. A page has up to 500 records, or
`limit` of them up to 1000. Pass `nextCursor` as `cursor` for the next page.

`completeUntil` says up to when the records do not change anymore. Muxon checks every hour that nothing was missed,
and what it finds late starts after this time. Bill only periods that end before it. If it falls more than a day
behind, Muxon raises the alert *Usage records are not complete*.

| Permission | Allows | Built-in role |
|---|---|---|
| `usage:read_all` | Records of all tenants | System administrator |
| `usage:read` | Records of one tenant | Tenant administrator |

## Plugins that check requests

A plugin that may check requests (`request-check`) is asked before Muxon creates or enlarges something:

- new VMs, also restored from a backup
- blueprint deployments
- resizes, added disks and added devices
- starting a stopped VM, also by a restart
- allocating a floating IP

It can let the request through, refuse it, or ask for [approval](approvals.md). A start and a floating IP cannot
wait for approval. The forms show before the request is sent what would happen, and what the plugin says about it,
such as the spend of the month. Plugins never change limits, and they are not asked while the license is read-only.

A plugin has 2 seconds to answer. If it does not, a setting of the plugin decides: the request goes through and the
audit log records `plugin:check_skipped`, which is the default, or it is refused until the plugin is back. A resize
that only makes a VM smaller is never refused for this. While a plugin that checks requests is down, Muxon raises an
alert.

A plugin with `usage-reader` can read the usage records, what each tenant has now and its limits.
