---
title: Automation and API
audience: user
---

# Automation and API

Use the API/CLI to automate.

To call the API as yourself, use an [API token](../admin-guide/identity-and-access.md#api-tokens).

Jobs that should not depend on a person sign in with a service account. See [Service accounts](../admin-guide/identity-and-access.md#service-accounts).

## Command line

The `muxon` command line manages tenants, VPCs, subnets, security groups, stacks and VMs, and calls any other API path with `muxon api`.

```bash
muxon login --endpoint https://muxon.example.com --token-stdin < token.txt
export MUXON_TENANT=default
muxon vm create web --datacenter east --compute-profile Small --disk 20
muxon vm list
```

For a job, set `MUXON_ENDPOINT`, `MUXON_CLIENT_ID`, `MUXON_CLIENT_SECRET` and `MUXON_TOKEN_URL` to use a service account.

## Requests that need approval (Enterprise)

With [approval rules](../admin-guide/approvals.md), a request can wait for approval. The API then answers with status 202, a `Location` header and an `approval` object, and without a VM, stack or job ID:

```json
{
  "approval": {
    "id": "5f0c…",
    "status": "WAITING",
    "approver": "TENANT",
    "reasons": ["16 vCPUs, more than 8 need approval"],
    "expiresAt": "2027-01-14T08:00:00Z"
  }
}
```

Check for `approval` before you read an ID. This applies to creating a VM, deploying a blueprint, resizing, adding a disk and moving an expiry date later. Send `approvalNote` with the request to tell the approver why you need it. For a new VM the field is `approval_note`.

Read the address in `Location` to follow the request. Once `status` is `APPROVED`, `result` has the IDs of the VMs and jobs. If an equal request already waits, the API answers 409 with code `APPROVAL_PENDING` and its ID.

On the command line, `muxon vm create` ends with an error that names the waiting request:

```bash
muxon approval list --mine
muxon approval get 5f0c…
muxon approval approve 5f0c…                       # as an approver
muxon approval reject 5f0c… --reason "Too large"
```

Terraform does not wait either: the apply fails and the VM is not in the state. After approval, import the VM.

## Terraform and OpenTofu

The `yorel-tech/muxon` provider manages tenants, datacenter grants, VPCs, subnets, security groups and their rules, stacks and VMs. It reads the same environment variables. It is not published to a registry yet; you build it from source.

```hcl
resource "muxon_vpc" "app" {
  tenant_id = data.muxon_tenant.this.id
  name      = "app"
  cidr      = "10.0.0.0/16"
}
```

Changing a VM's size, disks or network cards replaces the VM and destroys its disks, so read the plan before you apply it.

Build and setup steps, every command and every resource are in the [client README](https://github.com/yorel-tech/muxon-core/blob/main/clients/README.md).

## Cover
- Example cURL sequences for common tasks
- Pagination, filtering, idempotency
- SDK/CLI pointers if available
