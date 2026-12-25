---
title: Costs and Price Lists
audience: admin
---

# Costs and Price Lists

> Available in Muxon Enterprise (Nexus).

Showback tells you and your tenants what their VMs cost each month. It is a report for information, not an invoice.

## What is counted

Muxon records usage from the moment you install a version with showback. Earlier months cannot be reported.

| Item | Charged |
|---|---|
| vCPUs and memory | While the VM runs. A stopped VM is free unless the price list says otherwise. |
| Disks | From creation until the VM is deleted, also while it is stopped |
| Floating IPs | From allocation until release |

When a VM is resized in the middle of a month, each size is charged for the time it was used. Snapshots are not charged, because Muxon does not record their size.

## Set prices

1. In the system portal, open **Price lists** and choose to add one.
2. Pick the currency and the date from which the prices apply.
3. Enter a monthly price for each compute profile, and prices per vCPU and per GB of memory. VMs whose size matches no compute profile use the prices per vCPU and GB.
4. Enter a monthly price per GB for each storage class, and one for all other storage.
5. Enter a price per floating IP and choose whether stopped VMs are charged for vCPUs and memory.

Only the first price list may start in the past. To change prices later, add a price list that starts today or later. Earlier months keep the prices that applied then. You can edit or delete a price list until its start date has passed. A new currency can only start on the first day of a month.

## Read the report

Open **Costs** in the system portal and pick a month. The page lists every tenant. Open a tenant to see its stacks and VMs. **Download CSV** saves the report you see. Months start and end in UTC.

The page tells you when a part of the month has no prices.

## Who can see costs

| Permission | Allows | Built-in role |
|---|---|---|
| `price_list:read`, `price_list:manage` | See and change price lists | System administrator |
| `showback:read_all` | Report of all tenants | System administrator |
| `showback:read` | Report of one tenant | Tenant administrator |

Everyone who can create VMs in a tenant sees the estimated cost in the form.

## When the license is read-only

Usage is still recorded, and reports and estimates still work. Price lists cannot be changed.
