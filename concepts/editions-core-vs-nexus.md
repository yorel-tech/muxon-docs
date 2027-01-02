---
title: Editions — Core vs Nexus
audience: public
---

# Editions — Core vs Nexus

Muxon ships in two editions built on the same API:

- **Muxon Core** (open source, Apache-2.0) is a complete private cloud for one organisation: multi-tenancy, quotas, self-service VMs, stacks, tenant networking, catalogs, Active Directory login, and an API.
- **Muxon Nexus** (commercial) adds governance, resilience and scale for enterprise IT: approvals, leases, governed blueprints, cost showback, backups, high availability, advanced networking, and support.

Nexus is not a fork. It runs Core's API unchanged and adds endpoints and features on top, so Core automation keeps working after an upgrade to Nexus.

**Status legend:** ✅ available · 🧪 preview · 🗓️ planned

## Feature matrix

| Area | Core | Nexus adds |
|---|---|---|
| **Hypervisors** | ✅ Proxmox VE · 🧪 KVM via libvirt (experimental) | — |
| **Tenancy** | ✅ Tenants, datacenters, per-tenant datacenter grants (Org VDC equivalent), compute profiles, [memory overcommit on or off and a capacity view](../admin-guide/capacity.md) · 🗓️ quota enforcement on grants | ✅ [Guaranteed CPU and memory](../admin-guide/capacity.md) per tenant and VM, CPU and memory ratios, spare servers |
| **Identity** | ✅ OIDC login via Keycloak · ✅ built-in roles · 🗓️ local users managed in Muxon · 🗓️ Active Directory/LDAP wizard · 🗓️ custom roles · 🗓️ API tokens | 🗓️ Entra ID/Okta/SAML brokering, MFA policy, multiple directories, delegated administration |
| **Virtual machines** | ✅ Create, power, console, ISO, publish as template, cloud-init/sysprep customization, adopt existing Proxmox VMs, [placement groups](../user-guide/placement-groups.md) from three servers on, [USB devices](../admin-guide/vm-placement.md#offer-usb-devices) of the servers, [moves to another server](../admin-guide/moving-vms.md) · 🗓️ snapshots, reconfigure, disks/NICs, metrics | ✅ [Placement policies, GPUs and CPU types](../admin-guide/vm-placement.md) · 🗓️ rebalancing, maintenance mode |
| **Stacks & blueprints** (vApps) | ✅ Stacks · 🗓️ stack power operations · ✅ [YAML blueprints](../user-guide/blueprints.md) | ✅ [Published blueprints](../admin-guide/published-blueprints.md) with versions, sharing, request forms, approval and limits on day-2 actions |
| **Self-service governance** | Users deploy within their quota · ✅ expiry dates for VMs and stacks | ✅ [Approval rules](../admin-guide/approvals.md) on size, template and cost · ✅ [lease rules](../admin-guide/tenants-and-projects.md#limit-how-long-vms-run-enterprise) with reclaim |
| **Catalog** | ✅ Content libraries, templates, ISOs, datacenter distribution | 🗓️ Catalog item approval and lineage |
| **Networking** | ✅ VPCs, subnets, security groups (Proxmox SDN or VLAN) · 🧪 internet and NAT gateways, floating IPs, L4 load balancer, basic IPsec site-to-site VPN on a single edge node | 🗓️ HA edge pair, multi-tunnel VPN with failover, WireGuard, BGP, VPC peering |
| **Storage & data protection** | ✅ Storage classes and discovery · 🗓️ volumes and VM snapshots | ✅ [Backup policies](../admin-guide/vm-backups.md) with [self-service restore](../user-guide/backups.md), on Proxmox Backup Server, NFS or CIFS |
| **Cost** | 🗓️ Resource usage per tenant | ✅ [Showback](../admin-guide/showback.md) by compute profile and storage class, cost at request time, reports |
| **Integrations** | 🗓️ Webhooks | 🗓️ ServiceNow, Infoblox/phpIPAM, DNS registration |
| **Operations** | 🗓️ Task history, audit log viewer, Prometheus metrics, alerts | 🗓️ Audit export to syslog/SIEM, compliance reports |
| **Automation** | ✅ REST API (OpenAPI) · 🗓️ Terraform provider and CLI | — |
| **Extensibility** | 🧪 Plugin framework | 🗓️ Certified plugins |
| **Deployment** | ✅ Docker Compose install kit · 🗓️ Proxmox appliance with embedded Keycloak | ✅ [Three servers](../admin-guide/high-availability.md): Muxon goes on when one is lost, and is upgraded while people work |

Rows marked 🗓️ are on the roadmap and not yet released. Check the release notes for the current state.

## How Nexus overlays Core

- **One API.** Nexus runs Core's REST API unchanged and adds endpoints under `/api/v1`, so Core automation works against Nexus without changes.
- **Additive schema.** Nexus applies its own database migrations after Core's and never alters Core tables destructively.
- **Capabilities.** `GET /api/v1/info` lists the capabilities of the running edition, and the web console uses it to show or hide edition-specific screens.
- **Upgrading.** Moving from Core to Nexus means installing the Nexus services and a license against the same database. No data export or import is needed.

## Deployment and licensing

- **Core** is free and open source under the Apache License 2.0.
- **Nexus** is an annual subscription licensed per managed CPU socket, delivered as a signed license file. If you exceed the licensed sockets, Muxon shows a warning and allows a grace period; running workloads are never stopped. If a license expires, Nexus features become read-only and Core features keep working. See [Enterprise license](../admin-guide/enterprise-license.md).

## Web console differences

The web console is the same application in both editions. On Nexus it shows the additional screens (approvals, published blueprints, showback, backup policies, advanced networking) when the matching capability is present in `/api/v1/info`.
