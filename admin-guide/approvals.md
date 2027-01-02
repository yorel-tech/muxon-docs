---
title: Approvals
audience: admin
---

# Approvals

> Available in Muxon Enterprise (Nexus).

Approval rules hold large, expensive or special VM requests until someone else approves them. Without rules, nothing waits.

## Add a rule

In the system portal, open the tenant and choose **Approvals**, then **Add rule**. A request waits when it meets any condition of any rule:

| Condition | Looks at |
|---|---|
| vCPUs, GB of memory, GB of storage | Each VM |
| Templates | New VMs from these templates |
| Published blueprints | Stacks from these [published blueprints](published-blueprints.md), in any version |
| Monthly cost | The whole request, at today's prices. Needs a [price list](showback.md). |

A limit holds what is above it: with 8 vCPUs, a VM with 8 goes through and one with 9 waits.

Rules apply to new VMs, VMs restored from a [backup](vm-backups.md), blueprints, resizes and added disks. A change to an existing VM is checked only for what goes up, against the size it would have afterwards. A blueprint is one request, whatever its number of VMs.

To let users move expiry dates later only with approval, fill in **Renewals without approval** on the tenant's **Leases** tab. With 0, every later date waits. The current date stays in effect while the request waits, and Muxon does not delete the VM in that time.

A [plugin that checks requests](billing.md#plugins-that-check-requests) can also hold a request, for example one
over a budget.

## Who approves

Each rule names who approves:

- **Approvers of the tenant**: everyone with `approval:decide` in the tenant. Tenant administrators have it, and you can add it to a custom role.
- **Platform administrators**: everyone with `approval:decide_any`. They can also decide requests that wait for the tenant.

If a request meets several rules, one approval is enough. It has to come from the platform if one of the rules says so. Nobody can approve their own request, so tenant administrators need someone else too. System administrators who also have a role in the tenant are not held. The audit log records each time a rule did not hold them.

You can also make every new version of a published blueprint wait for a second person. See [Let a second person approve versions](published-blueprints.md#let-a-second-person-approve-versions).

## Decide on a request

Approvers get an email, if your installation can send email, and see the number of waiting requests next to **Approvals** in the menu. A request shows the VMs, the size before and after, the cost and the reasons.

- **Approve** carries the request out at once, as the requester. Muxon checks quota and the requester's permissions again. If a check fails, you see why and the request keeps waiting.
- **Reject** needs a reason, which the requester sees.

If a template or blueprint changed so that the result would be different, the approval is refused and the requester has to send the request again.

A request that nobody decides about ends after 14 days. To change that, set `muxon.approvals.expire-after` (`MUXON_APPROVALS_EXPIRE_AFTER`) on `nexus-services`, for example to `7d`. It applies to new requests. Waiting requests do not reserve quota.

## Permissions

| Permission | Allows | Built-in role |
|---|---|---|
| `approval_rules:manage` | Add, change and delete rules, and set whether versions of blueprints need approval | System administrator |
| `approval:decide_any` | Decide requests of all tenants | System administrator |
| `approval:decide` | Decide requests of one tenant that wait for the tenant | Tenant administrator |

## Passwords

A waiting request can contain a guest password or an answer file. Muxon stores it encrypted, never shows it to the approver, and erases it when the request ends.

## When the license is read-only

Rules do not apply, so nobody is stopped from creating VMs. Waiting requests cannot be approved or rejected, but can be cancelled, and still end after their time.
