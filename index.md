---
title: Muxon Documentation
audience: public
---

# Muxon Documentation

Welcome to the Muxon documentation for **Muxon Core** (OSS) and **Muxon Nexus** (Enterprise).

## What you can do here

- Learn key concepts and architecture
- Install and operate the platform
- Use the UI and API to provision and manage resources

## Editions

- **Core (OSS):** baseline resource orchestration
- **Nexus (Enterprise):** enterprise extensions (overcommit policies, advanced content library, multi-IdP, and more)

---

## Concepts

Foundational ideas and platform architecture.

| Document | Topic |
|----------|-------|
| [Overview](concepts/overview.md) | What Muxon is and main building blocks |
| [Platform Architecture](concepts/platform-architecture.md) | Control plane services and data flow |
| [Editions — Core vs Nexus](concepts/editions-core-vs-nexus.md) | Feature and deployment differences |
| [Tenancy and Identity](concepts/tenancy-and-identity.md) | Tenants, projects, and identity |
| [Providers and Clusters](concepts/providers-and-clusters.md) | Infrastructure providers |
| [Resources and Classes](concepts/resources-and-classes.md) | VM classes, networks, storage |
| [API and Extensibility](concepts/api-and-extensibility.md) | REST API and extension points |

---

## Admin Guide

Install, configure, and operate the platform.

| Document | Topic |
|----------|-------|
| [Overview](admin-guide/overview.md) | Audience and documentation map |
| [Install Core](admin-guide/install-core.md) | Docker, Kubernetes/Helm, appliance |
| [Install Nexus](admin-guide/install-nexus.md) | Enterprise Helm deployment |
| [Three servers](admin-guide/high-availability.md) | High availability: install, operate, recover (Enterprise) |
| [Enterprise License](admin-guide/enterprise-license.md) | Install, renew, socket count |
| [Proxmox Appliance Deploy](admin-guide/proxmox-appliance-deploy.md) | Proxmox-specific appliance |
| [Configuration](admin-guide/configuration.md) | System settings |
| [Identity and Access](admin-guide/identity-and-access.md) | IdP, roles, RBAC |
| [Providers](admin-guide/providers.md) | Register hypervisor backends |
| [Node Clusters](admin-guide/node-clusters.md) | Cluster inventory |
| [Datacenters](admin-guide/datacenters.md) | Datacenter topology |
| [Networking](admin-guide/networking.md) | Networks and fabrics |
| [Storage](admin-guide/storage.md) | Storage classes and volumes |
| [VM Classes](admin-guide/vm-classes.md) | Compute profiles |
| [Tenants and Projects](admin-guide/tenants-and-projects.md) | Multi-tenancy setup |
| [Content Library Publish](admin-guide/content-library-publish-guide.md) | Template publishing |
| [Guest Customization Templates](admin-guide/guest-customization-templates.md) | Cloud-init / sysprep templates |
| [Costs and Price Lists](admin-guide/showback.md) | Showback per tenant (Enterprise) |
| [Billing with a Plugin](admin-guide/billing.md) | Usage records, and plugins that check requests (Enterprise) |
| [Published blueprints](admin-guide/published-blueprints.md) | Offer blueprints to tenants in fixed versions (Enterprise) |
| [Approvals](admin-guide/approvals.md) | Hold large requests until someone approves them (Enterprise) |
| [Monitoring and Logging](admin-guide/monitoring-and-logging.md) | Observability |
| [Capacity, Overcommit and Guarantees](admin-guide/capacity.md) | What servers can hold, memory overcommit, guaranteed capacity (Enterprise) |
| [VM Placement, Devices and CPU Types](admin-guide/vm-placement.md) | How Muxon chooses servers; USB devices; placement policies and GPUs (Enterprise) |
| [Move VMs to Another Server](admin-guide/moving-vms.md) | Move running and stopped VMs, and what prevents it |
| [VM Backups](admin-guide/vm-backups.md) | Backup policies, recommended setup and restore tests (Enterprise) |
| [Plugins](admin-guide/plugins.md) | Add features with plugins, and what happens when one is down |
| [Backup and DR](admin-guide/backup-and-dr.md) | Backup and recovery of Muxon itself |
| [Upgrades and Migrations](admin-guide/upgrades-and-migrations.md) | Version upgrades |
| [Hardening and Compliance](admin-guide/hardening-and-compliance.md) | Security posture |
| [Troubleshooting](admin-guide/troubleshooting.md) | Common operator issues |

---

## User Guide

Tenant workflows in the UI and API.

| Document | Topic |
|----------|-------|
| [Overview](user-guide/overview.md) | What tenant users can do |
| [Onboarding](user-guide/onboarding.md) | Getting started |
| [Projects and Access](user-guide/projects-and-access.md) | Project scope and permissions |
| [Create VM](user-guide/create-vm.md) | Provision a workload |
| [Manage VM](user-guide/manage-vm.md) | Lifecycle operations |
| [Placement Groups, Devices and CPU Types](user-guide/placement-groups.md) | Keep VMs apart or together; use a USB device, or a GPU (Enterprise) |
| [Back Up and Restore a VM](user-guide/backups.md) | Backups, restore and deleted VMs (Enterprise) |
| [Blueprints](user-guide/blueprints.md) | Deploy a set of VMs as a stack |
| [Guest Customization](user-guide/guest-customization.md) | OS customization |
| [Images and Templates](user-guide/images-and-templates.md) | Catalog items |
| [Storage Operations](user-guide/storage-operations.md) | Volumes and snapshots |
| [Networking Operations](user-guide/networking-operations.md) | Attach networks |
| [Quotas and Usage](user-guide/quotas-and-usage.md) | Limits and consumption |
| [Automation and API](user-guide/automation-and-api.md) | API and automation |
| [Troubleshooting](user-guide/troubleshooting.md) | End-user issues |

---

## For developers

Internal setup, architecture, and build docs live in [`muxon-core/dev-docs/`](../muxon-core/dev-docs/).
