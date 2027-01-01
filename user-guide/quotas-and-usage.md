---
title: Quotas and Usage
audience: user
---

# Quotas and Usage

View and manage resource consumption.

## Cover
- Where to see quotas/usage in UI
- Handling quota exceed errors
- Requesting increases (workflow)
- Per-project vs. per-tenant limits

## Guaranteed CPU and memory

In Muxon Enterprise, your tenant can have a part of its limits guaranteed. **Datacenters** shows how much, and how much of it your VMs use. That part is always there. The rest of your limit is there while the datacenter has room.

Each VM gets the same percentage of its own size. To give an important VM more, open it and choose **Change guarantee**, or fill in the guarantee when you create it. An empty field goes back to the percentage. The VM keeps running.

If a new VM is refused because too little is left, set its guarantee to 0, or lower that of another VM.

## Monthly costs

In Muxon Enterprise, tenant administrators find **Costs** in the tenant portal. It shows what each VM and stack cost in a month, and you can download it as CSV. The report is for information and is not an invoice.

When you create a VM or deploy a blueprint, the form shows the estimated monthly cost if your administrator has set prices. The estimate assumes that the VMs run all month. See [Costs and Price Lists](../admin-guide/showback.md) for what is counted.
