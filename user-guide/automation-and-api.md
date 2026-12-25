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
