---
title: Tenants and Projects
audience: admin
---

# Tenants and Projects

Create and manage tenant isolation.

## Cover
- Creating tenants/projects
- Assigning roles and quotas
- Cross-tenant isolation vs shared services
- Lifecycle (suspend, delete, archive)

To guarantee a part of its limits to a tenant, see [Capacity, Overcommit and Guarantees](capacity.md#guarantee-capacity-to-a-tenant-enterprise).

To let a tenant use [USB devices](vm-placement.md#offer-usb-devices) or [GPUs](vm-placement.md#offer-gpus-and-other-devices-enterprise), see VM Placement.

## Limit how long VMs run (Enterprise)

Open the tenant and choose **Leases**. Every field is optional:

- **Default length in days**: new VMs and stacks get this when their creator picks no date.
- **Longest length in days**: how far ahead a date can be. Every new VM and stack then has a date.
- **Number of renewals**: how often users can move a date later.
- **Renewals without approval**: later renewals wait until someone [approves](approvals.md) them.
- **Delete expired VMs after days**: expired VMs are stopped and kept until you fill this in.

VMs and stacks that exist keep running without a date. **Apply to existing VMs** gives them one, counted
from now.

Deletion removes the VMs with their disks and cannot be undone. The days start when you turn deletion on,
also for VMs that expired long ago, and whoever set the date gets an email a day before.

While your license is expired or missing, these rules do not apply, and Muxon neither stops nor deletes
expired VMs.
