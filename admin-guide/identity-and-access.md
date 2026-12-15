---
title: Identity and Access
audience: admin
---

# Identity and Access

Set up authentication and authorization for platform admins and tenants.

## Cover
- OIDC/OAuth setup, token handling
- Roles/permissions model (platform vs tenant scope)
- Service accounts/API tokens
- Auditing and least-privilege guidance

## Roles and permissions

Every API endpoint requires one of the following, and anything else is denied:

- **A permission action**, such as `vm:create`. The caller must hold the action through a role binding.
- **Any authenticated user.** Used for endpoints that only describe the caller, such as `/api/v1/me/capabilities` and `/api/v1/tenants/current`.
- **No authentication.** Only `/api/v1/status`, `/api/v1/info` and `/healthz`.

An endpoint with no declared requirement is rejected with HTTP 403, and the API service refuses to start if any endpoint is missing one. There is no "allowed by default".

### Scopes

- **System** actions (datacenters, providers, nodes, storage, platform roles, tasks) apply to the whole platform. They are granted only by role bindings at system scope. A role bound to a tenant never grants a system action.
- **Tenant** actions (VMs, VPCs, stacks, tenant users) apply inside one tenant. On `/api/v1/tenants/{tenantId}/...` they are checked against the roles that apply to that tenant.

### Built-in roles

| Role | Scope | Holds |
|---|---|---|
| `system:admin` | system | Every action, including actions added by the enterprise edition and by plugins. |
| `tenant:admin` | tenant | Every tenant-scoped action: VMs, compute profiles, content libraries, VPCs and their contents, subnet access, IPAM, stacks, tenant users and tenant roles. |
| `workload:operator` | tenant | Create and operate VMs (`vm:create`, `vm:read`, `vm:edit`, `vm:manage`, `vm:console`), `compute_profile:read`, `compute_profile:edit`, `content_library:read`, read networking (`vpc:read`), and manage stacks (`stack:read`, `stack:edit`, `stack:manage`). Cannot change networks. |
| `workload:user` | tenant | Read-only: `vm:read`, `vm:console`, `compute_profile:read`, `content_library:read`, `vpc:read`, `stack:read`. |

### Networking and stack permissions

| Action | Allows |
|---|---|
| `vpc:read` | List and read VPCs and everything inside them, and the tenant's effective network capabilities. |
| `vpc:manage` | Create and delete VPCs. |
| `vpc:edit` | Update a VPC. |
| `network:edit` | Create, update and delete subnets, route tables, security groups and rules, internet and NAT gateways, floating IPs and load balancers inside a VPC. |
| `subnet_rbac:manage` | Grant and revoke access to a subnet. |
| `ipam:manage` | Create and release IPAM prefix delegations. |
| `stack:read` / `stack:edit` / `stack:manage` | Read, update, and create or delete stacks. |
| `network_policy:read` / `network_policy:manage` | Read and change a tenant's network policy (system administrators). |
| `network_operation:read` / `network_operation:reconcile` | Inspect and reconcile provider network operations (system administrators). |
| `task:read` / `task:manage` | Read, create and cancel orchestration tasks across all tenants (system administrators). Tenant users see their own jobs through `/api/v1/jobs`. |

### All core actions

| Action | Scope | Description |
|---|---|---|
| `system:settings` | system | Update system settings |
| `system:user:read` | system | Read system user |
| `system:user:edit` | system | Edit system user |
| `system:user:manage` | system | Manage system user |
| `provider:read` | system | Read provider |
| `provider:edit` | system | Edit provider |
| `provider:manage` | system | Manage provider |
| `node:read` | system | Read hypervisor nodes |
| `node:edit` | system | Edit hypervisor nodes |
| `node:manage` | system | Manage hypervisor nodes |
| `node_cluster:read` | system | Read node clusters |
| `node_cluster:edit` | system | Edit node clusters |
| `node_cluster:manage` | system | Manage node clusters |
| `storage_class:read` | system | Read storage classes |
| `storage_class:edit` | system | Edit storage classes |
| `storage_class:manage` | system | Manage storage classes |
| `provider_storage:read` | system | Read provider storage inventory |
| `provider_storage:edit` | system | Sync or modify provider storage mappings |
| `storage_override:read` | system | Read storage class overrides |
| `storage_override:edit` | system | Edit storage class overrides |
| `storage_override:manage` | system | Manage storage class overrides |
| `role:read` | system | Read platform roles |
| `role:edit` | system | Edit platform roles |
| `role:manage` | system | Manage platform roles |
| `permission:read` | system | List permission catalog |
| `user:read` | tenant | Read user |
| `user:edit` | tenant | Edit user |
| `user:manage` | tenant | Manage user |
| `tenant:read` | system | Read tenant |
| `tenant:read-settings` | system | Read tenant settings |
| `tenant:edit` | system | Edit tenant |
| `tenant:manage` | system | Manage tenant |
| `datacenter:read` | system | Read datacenter |
| `datacenter:edit` | system | Edit datacenter |
| `datacenter:manage` | system | Manage datacenter |
| `tenant:datacenter:read` | tenant | Read tenant datacenter grants |
| `role_binding:read` | system | Read role bindings |
| `role_binding:edit` | system | Edit role bindings |
| `role_binding:manage` | system | Manage role bindings |
| `tenant:settings` | tenant | Update tenant settings |
| `tenant_role:read` | tenant | Read tenant custom roles |
| `tenant_role:edit` | tenant | Edit tenant custom roles |
| `tenant_role:manage` | tenant | Manage tenant custom roles |
| `vm:create` | tenant | Create VM |
| `vm:read` | tenant | Read vm |
| `vm:edit` | tenant | Edit vm |
| `vm:manage` | tenant | Manage vm |
| `vm:console` | tenant | View vm console |
| `vm:delete` | tenant | Delete vm |
| `compute_profile:create` | tenant | Create compute profile |
| `compute_profile:read` | tenant | Read compute profile |
| `compute_profile:edit` | tenant | Edit compute profile |
| `compute_profile:manage` | tenant | Manage compute profile |
| `content_library:read` | tenant | Read content library |
| `content_library:write` | tenant | Write to content library |
| `content_library:publish_template` | tenant | Publish VM as template to content library |
| `stack:read` | tenant | Read stacks |
| `stack:edit` | tenant | Edit stacks |
| `stack:manage` | tenant | Manage stacks (create/delete) |
| `vpc:read` | tenant | Read VPCs and subnets |
| `vpc:edit` | tenant | Edit VPCs and subnets |
| `vpc:manage` | tenant | Manage VPCs (create/delete) |
| `subnet_rbac:manage` | tenant | Manage subnet access bindings |
| `network_policy:read` | system | Read tenant network policy |
| `network_policy:manage` | system | Manage tenant network policy |
| `fabric_network:manage` | system | Manage fabric networks |
| `public_ip_pool:manage` | system | Manage public IP pools |
| `network_edge_node:manage` | system | Manage network edge nodes |
| `datacenter_network_capabilities:manage` | system | Manage datacenter network capabilities |
| `network:edit` | tenant | Create, update and delete resources inside a VPC (subnets, routes, security groups, gateways, floating IPs, load balancers) |
| `ipam:manage` | tenant | Manage IPAM prefix delegations |
| `network_operation:read` | system | Read provider network operations |
| `network_operation:reconcile` | system | Reconcile provider network operations |
| `task:read` | system | Read orchestration tasks across all tenants |
| `task:manage` | system | Create and cancel orchestration tasks |
| `plugin:read` | system | Read plugin registry |
| `plugin:manage` | system | Register, activate, and manage plugins |
