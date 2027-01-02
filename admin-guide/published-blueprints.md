---
title: Published blueprints
audience: admin
---

# Published blueprints

> Available in Muxon Enterprise (Nexus).

A published blueprint is a [blueprint](../user-guide/blueprints.md) that you prepare once and offer to others in fixed versions. Users fill in your form, do not see the YAML, and can do later only what you allow with the VMs.

| | Published by the platform | Published by a tenant |
|---|---|---|
| Who manages it | `published_blueprint:manage`, which system administrators have | `blueprint:publish` in the tenant, which tenant administrators have |
| Where | **Published blueprints** in the system portal | **Published blueprints** in the tenant portal |
| Who can deploy it | Users of the tenants you share it with | Users of that tenant |
| Where VM templates are looked up | Platform content libraries | Platform content libraries and those of the tenant |

Users can still create VMs by hand, within their quota and [approval rules](approvals.md).

## Publish a blueprint

1. Try the YAML first as a basic blueprint in a test tenant. Publishing checks the format and the templates, but subnets and compute profiles differ between tenants and are checked only when someone deploys.
2. Open **Published blueprints** and choose **New published blueprint**. In a tenant you can start from a basic blueprint. The draft gets a copy of it.
3. Edit the draft and choose **Save draft**. Nobody else sees it.
4. Choose **Publish** and say what is new.
5. For a blueprint of the platform, open **Sharing** and choose the tenants. A new blueprint is shared with nobody.

A version never changes. To change something, save the draft and publish again. New stacks get the newest version, and stacks that exist stay as they are. The page of a stack shows its version.

If a version has a mistake, **Retire** it on the **Versions** tab. The version before it is then offered again. **Bring back** undoes that. **Compare with the draft** shows what changed since.

You can delete a published blueprint only when no stack or VM from it exists, no request for it waits, and no approval rule names it.

### Templates

Muxon looks up the VM templates in the YAML when you publish and keeps their IDs. A template with the same name that someone adds later does not change the version. The `template` field must be a fixed name or ID, or exactly one input of the type `template`. If you delete a template that a version uses, deployments are refused until you publish a new version.

## Arrange the form

Under **Form for users** in the draft you can:

- Add sections with a title and a description, and put each input in one. Inputs without a section come last.
- Show an input only while another one has a certain value. It needs a default, which Muxon uses while the input is hidden.

The inputs come from the saved YAML, so save the draft after you add one. **Preview form** shows what users see.

For example, with these inputs, show `replicas` only while `highAvailability` is **Yes**:

```yaml
inputs:
  highAvailability:
    type: boolean
    title: High availability
    default: false
  replicas:
    type: integer
    title: Number of replicas
    default: 1
    minimum: 1
    maximum: 5
```

## Decide what users can do later

Under **What users may do with the VMs later**, clear what you do not want to allow: resizing, disks, network cards, USB and PCI devices, snapshots, ISOs, publishing as a template, or deleting. Versions from before Muxon could add devices do not allow it, so publish a new one if users need it. Users can always start, stop and restart the VMs, open the console, and change the expiry date.

The rule belongs to the VM, also with API tokens, the CLI and Terraform. It does not apply to VMs that users add to the stack by hand. These users are not bound by it, and the audit log records each time:

- Users with `published_blueprint:manage` who also have a role in the tenant.
- For a blueprint of a tenant, users with `blueprint:publish` in it.

If you do not allow deleting, the VMs use the quota of the tenant until one of these users or a [lease rule](tenants-and-projects.md#limit-how-long-vms-run-enterprise) deletes them.

## Let a second person approve versions

On **Published blueprints** in the system portal, tick **A second person has to approve every new version**. This needs `approval_rules:manage` and applies to the platform and all tenants. It is off by default.

A version then waits under **Approvals**, where the approver sees what changes against the version that is offered. Another system administrator decides about blueprints of the platform. Another approver of the tenant, or a system administrator, decides about those of a tenant. Nobody can approve their own version. If you save the draft again while it waits, the approval is refused and you have to send it again.

To hold deployments instead, name the blueprint in an [approval rule](approvals.md).

## Using the API

| Path below `/api/v1` | For |
|---|---|
| `/published-blueprints` | Drafts, versions and sharing of the platform |
| `/tenants/{tenantId}/managed-blueprints` | Drafts and versions of a tenant |
| `/tenants/{tenantId}/published-blueprints` | What a tenant can deploy, without the YAML |

Send the `revision` you read when you save or publish a draft. If someone else saved it since, the API answers with 409.

## When the license is read-only

Published blueprints can be read, but not changed or deployed. The limits on later actions do not apply, so nobody is stopped from managing VMs.
