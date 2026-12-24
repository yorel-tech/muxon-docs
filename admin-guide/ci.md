# CI/CD

Muxon uses **separate GitHub repositories** for each package. Locally they are sibling checkouts under `development/`.

| Repo | Visibility |
|------|------------|
| `muxon-core` | Public |
| `muxon-core-build` | Public |
| `muxon-web` | Public (common) |
| `muxon-docs` | Public (common) |
| `muxon-enterprise` | Private |
| `muxon-enterprise-build` | Private |
| `muxon-design` | Private |
| `openspec` | Private |

Build helpers:

- OSS: `muxon-core-build`
- Enterprise/appliance: `muxon-enterprise-build`

`muxon-web` and `muxon-docs` are common packages (their own repos, not owned by Core or Enterprise).

## Required public PR checks (`muxon-core`)

Protect `muxon-core` `main` so Core-affecting merges require:

- **`core-build`**
- **`enterprise-compatibility`** (opaque status from `muxon-enterprise` CI)
- Public aggregate checks as configured in the Core repo

Web/docs-only PRs live in their own repos and do not require Enterprise compatibility by default.

## Image builds

```bash
cd muxon-core-build && ./scripts/publish-images-to-ghcr.sh oss
```

Enterprise images/appliances use `muxon-enterprise-build`.

## Appliance builds

```bash
# from muxon-enterprise-build repo workflows
gh workflow run appliance-build.yml -f variant=enterprise -f version=0.1.0
```

## Integration tests

Core's integration tests run in `muxon-enterprise`, on the self-hosted lab runner (`muxon-lab`):

- after every merge to `muxon-enterprise` `main`
- every night at 02:00 UTC
- on demand

A run is green only when tests ran, all of them passed and none were skipped. The run summary shows the counts.

```bash
# test a Core branch; only use code you trust
gh workflow run integration-tests.yml -R yorel-tech/muxon-enterprise -f core_ref=main
```

They do not run on pull requests.

### Proxmox server for the VM and disk tests

Some tests create VMs on a real Proxmox server. Each run creates that server as a VM in the lab's Muxon, with 4 CPUs and 8 GB of memory, and deletes it afterwards. If a run is cancelled before it can clean up, the next run deletes the VM. Its name starts with `muxon-its-proxmox-`.

Set this up once:

1. In the lab's Muxon, make sure one tenant has a datacenter with nested virtualization and a published `proxmox-ve-9.3` template.
2. Create a [service account](identity-and-access.md#service-accounts) with the role `workload:operator` in that tenant.
3. In `muxon-enterprise`, open **Settings > Secrets and variables > Actions** and add:

| Name | Kind | Value |
|---|---|---|
| `LAB_MUXON_URL` | Variable | Address of the lab's Muxon, for example `https://muxon.example` |
| `LAB_MUXON_TOKEN_URL` | Variable | `https://<keycloak>/realms/<realm>/protocol/openid-connect/token` |
| `LAB_MUXON_TENANT_ID` | Variable | ID of the tenant |
| `LAB_MUXON_GRANT_ID` | Variable | ID of the tenant's access to the datacenter. It is the `id` of the entry in `GET /api/v1/tenants/{tenantId}/datacenters`, which needs a tenant or system administrator |
| `LAB_MUXON_CLIENT_ID` | Variable | Client ID of the service account |
| `LAB_MUXON_CLIENT_SECRET` | Secret | Its client secret |
| `LAB_MUXON_CA_CERT` | Variable | The CA certificate in PEM form, only if the lab uses a private one |

A run fails when one of these is missing. To run without the Proxmox server, start the workflow with `scope=suite`. To run only the tests that use it, choose `scope=proxmox`.
