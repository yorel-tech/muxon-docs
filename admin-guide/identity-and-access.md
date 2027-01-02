---
title: Identity and Access
audience: admin
---

# Identity and Access

Set up authentication and authorization for platform admins and tenants.

## Cover
- OIDC/OAuth setup, token handling
- Roles/permissions model (platform vs tenant scope)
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
| `system:admin` | system | Every action, including actions added by the enterprise edition and by plugins. In Enterprise it covers less inside a tenant, see [System administrators inside a tenant](#system-administrators-inside-a-tenant). |
| `tenant:admin` | tenant | Every tenant-scoped action: VMs, compute profiles, content libraries, VPCs and their contents, subnet access, IPAM, stacks, blueprints, tenant users and tenant roles. |
| `workload:operator` | tenant | Create and operate VMs (`vm:create`, `vm:read`, `vm:edit`, `vm:manage`, `vm:console`), `compute_profile:read`, `compute_profile:edit`, `content_library:read`, read networking (`vpc:read`), manage stacks (`stack:read`, `stack:edit`, `stack:manage`), read and deploy blueprints (`blueprint:read`), and read the tenant's datacenters and quotas (`tenant:datacenter:read`). Cannot change networks or blueprints. |
| `workload:user` | tenant | Read-only: `vm:read`, `vm:console`, `compute_profile:read`, `content_library:read`, `vpc:read`, `stack:read`, `blueprint:read`, `tenant:datacenter:read` (the tenant's datacenters and quotas). |

### Networking and stack permissions

| Action | Allows |
|---|---|
| `vpc:read` | List and read VPCs and everything inside them, and the tenant's effective network capabilities. |
| `vpc:manage` | Create and delete VPCs. |
| `vpc:edit` | Update a VPC. |
| `network:edit` | Create, update and delete subnets, route tables, security groups and rules, internet and NAT gateways, floating IPs, load balancers and VPN tunnels inside a VPC. |
| `subnet_rbac:manage` | Grant and revoke access to a subnet. |
| `ipam:manage` | Create and release IPAM prefix delegations. |
| `stack:read` / `stack:edit` / `stack:manage` | Read, update, and create or delete stacks. |
| `blueprint:read` / `blueprint:manage` | Read, and create, edit or delete blueprints. Deploying one needs `blueprint:read`, `stack:manage` and `vm:manage`. |
| `network_policy:read` / `network_policy:manage` | Read and change a tenant's network policy (system administrators). |
| `network_operation:read` / `network_operation:reconcile` | Inspect and reconcile provider network operations (system administrators). |
| `task:read` / `task:manage` | Read, create and cancel orchestration tasks across all tenants (system administrators). Tenant users follow their work through the resource itself, such as the VM. |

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
| `blueprint:read` | tenant | Read blueprints |
| `blueprint:manage` | tenant | Create, edit and delete blueprints |
| `vpc:read` | tenant | Read VPCs and subnets |
| `vpc:edit` | tenant | Edit VPCs and subnets |
| `vpc:manage` | tenant | Manage VPCs (create/delete) |
| `subnet_rbac:manage` | tenant | Manage subnet access bindings |
| `network_policy:read` | system | Read tenant network policy |
| `network_policy:manage` | system | Manage tenant network policy |
| `fabric_network:manage` | system | Manage fabric networks |
| `public_ip_pool:manage` | system | Manage public IP pools |
| `network_edge_node:manage` | system | Register, change, deactivate and delete network edge nodes. Creating, updating and recreating their VMs needs `datacenter:manage`. |
| `datacenter_network_capabilities:manage` | system | Manage datacenter network capabilities |
| `network:edit` | tenant | Create, update and delete resources inside a VPC (subnets, routes, security groups, gateways, floating IPs, load balancers, VPN tunnels) |
| `ipam:manage` | tenant | Manage IPAM prefix delegations |
| `network_operation:read` | system | Read provider network operations |
| `network_operation:reconcile` | system | Reconcile provider network operations |
| `task:read` | system | Read orchestration tasks across all tenants |
| `task:manage` | system | Create and cancel orchestration tasks |
| `plugin:read` | system | Read plugin registry |
| `plugin:manage` | system | Register, activate, and manage plugins |

## What a tenant role reaches

A role held in one tenant works on that tenant's paths, `/api/v1/tenants/{tenantId}/...`. It does not allow endpoints that cover every tenant, such as `/api/v1/jobs` or `/api/v1/platform/content-libraries`. Those need a system role. Tenant users see the platform content libraries shared with them through their tenant's content library paths.

Two kinds of endpoint have no tenant in their path and still accept a person's tenant role:

- `/api/v1/compute-profiles`, where Muxon checks the tenant that owns each profile.
- `/api/v1/idps/{idpId}/users`, where a tenant admin picks the user to add to the tenant.

## System administrators inside a tenant

In Core, a system administrator has full access to every tenant.

In Enterprise, a system administrator manages every tenant but does not get into its workloads:

| Area | Without a role in the tenant |
|---|---|
| Tenant, datacenter grants, quotas, network policy, settings | Full access |
| Tenant users and roles | Full access |
| VMs, their tasks, usage overview | View only |
| VM consoles, content libraries, changes to VMs, and networks and stacks | No access |

The same limit applies to custom roles bound at system scope. A role bound to all tenants (`tenant_global`) counts in full in every tenant. On the system **Tasks** page, system administrators can still cancel jobs of any tenant.

### Get temporary access

When you need to work inside a tenant, for example to help with a VM:

1. Open **Tenants**, select the tenant, and choose **Get temporary access**.
2. Choose a role and how long you need it.
3. Choose **Go to Tenant Portal**.

While you have it, the tenant portal shows the role with a clock beside your name. Ten minutes before the end, a banner counts down the time left. Choose **Extend by 1 hour** there if you need longer.

The access ends by itself. To end it sooner, remove yourself from the tenant's **Users** tab. Through the API, add yourself to the tenant's users with an `expiresAt`. Without one, the request is refused.

## Audit of role changes

Muxon records every role that is given, changed or removed, with the person who did it, in the `audit_logs` table. A tenant's administrators see the latest changes in their tenant, including temporary access, under **Access Changes** on the tenant dashboard.

To list the latest changes in all tenants and in the system scope:

```sql
SELECT a.created_at, u.username AS changed_by, a.action, a.payload->'data' AS details
FROM audit_logs a LEFT JOIN idp_users u ON u.id = a.actor_user_id
WHERE a.action LIKE 'role_binding:%'
ORDER BY a.created_at DESC LIMIT 50;
```

## Local accounts

Open **Access > Accounts** to create the people who sign in with a password kept by Muxon's Keycloak.

1. Choose **Create account** and enter a username, email, name and password.
2. Leave the password temporary so the person has to choose their own at first sign-in.
3. Give them a role under **Users** (platform) or on a tenant's **Users** tab. An account without a role can sign in but cannot do anything.

The menu on a row changes the details, resets the password, disables or deletes the account. Disabling and resetting end the account's sessions. Deleting also removes its roles. You cannot disable or delete your own account, and only a `system:admin` can change the account of someone with a platform role.

## Active Directory and LDAP

Muxon can use one directory. People sign in with their directory username and password, and Muxon never writes to the directory.

1. Open **Access > Sign-in** and choose **Connect a directory**.
2. Choose Active Directory or LDAP and enter the server address, the bind DN and its password, the users DN and, to give roles to groups, the groups DN.
3. Choose **Test connection**, then **Save**.

Use `ldaps://` or StartTLS. The certificate of the directory server must be trusted by Keycloak. A user filter such as `(memberOf=CN=muxon,OU=Groups,DC=example,DC=com)` limits who can sign in.

Keycloak picks up changed accounts every 15 minutes. **Sync now** does it at once. **Disconnect** removes the connection and every group role; directory users can no longer sign in.

### Give a group a role

Under **Group roles**, choose **Add group role**, then the group, the role, and the platform or a tenant. Every member gets the role. Only built-in roles can be given to groups.

- A member appears in user lists after their first sign-in, marked with the group.
- Removing someone from the group in the directory takes the role away when their token is renewed, or within 5 minutes.
- In Enterprise, you cannot give a tenant role to a group you are in, because your own tenant roles have to expire.

## Keycloak permissions Muxon needs

Accounts and the directory are managed through the service account of the `muxon-api` client. It needs these client roles of `realm-management`: `view-users`, `view-groups`, `query-groups`, `manage-users`, `view-realm` and `manage-realm`.

New installs with the bundled Keycloak have them. An install made before this feature, or one that uses its own Keycloak, needs them added once: in the Keycloak admin console, open the realm, then **Clients > muxon-api > Service accounts roles > Assign role**, filter by client roles, and add the six roles. Until then the Accounts page and the directory settings show an error.

`manage-realm` and `manage-users` are powerful. Keep the `muxon-api` client secret as safe as an administrator password.

## Service accounts

Use a service account when a script or CI job calls the API without a person signing in. It is a Keycloak client with its own secret. To call the API as yourself instead, use an [API token](#api-tokens).

1. In the Keycloak admin console, open the realm Muxon uses and create a client, for example `muxon-ci`. Turn on **Client authentication** and **Service accounts roles**, and turn off **Standard flow** and **Direct access grants**.
2. Copy the secret from the client's **Credentials** tab into your CI system's secret store.
3. Give it a role in one tenant, signed in as a system administrator or that tenant's administrator:

   ```bash
   curl -X POST "$MUXON_URL/api/v1/tenants/$TENANT_ID/users" \
     -H "Authorization: Bearer $ADMIN_TOKEN" -H "Content-Type: application/json" \
     -d '{"bindings":[{"roleName":"workload:operator","subjectType":"service_account",
          "subjectId":"muxon-ci","scopeType":"tenant","scopeId":"'"$TENANT_ID"'"}]}'
   ```

4. In the job, get a token and call the API. Tokens are short-lived, so request a new one when a call returns 401.

   ```bash
   TOKEN=$(curl -s "$KEYCLOAK_URL/realms/$REALM/protocol/openid-connect/token" \
     -d grant_type=client_credentials -d client_id=muxon-ci -d client_secret="$CI_SECRET" | jq -r .access_token)
   curl -H "Authorization: Bearer $TOKEN" "$MUXON_URL/api/v1/tenants/$TENANT_ID/vms"
   ```

A service account with a tenant role can only use that tenant's paths, `/api/v1/tenants/{tenantId}/...`. Other endpoints, including `/api/v1/jobs` and `/api/v1/compute-profiles`, return 403. To list the compute profiles the tenant can use, call `GET /api/v1/tenants/{tenantId}/compute-profiles`. To follow a VM that is being created, read the VM itself.

`workload:operator` is enough to create, operate and delete VMs. Avoid `tenant:admin`, which can also add users.

To remove access, delete the account from the tenant's users, or disable the client in Keycloak. Set `expiresAt` on the binding for temporary access.

## Custom roles

A custom role is a name and a list of permissions. Use one when the built-in roles give too much or too little.

1. In the system portal, open **Roles** and choose **New role**, or **Copy** a built-in role.
2. Choose the kind. A **tenant role** is given to someone in a tenant and cannot hold system permissions. A **platform role** is given to a system user.
3. Choose the permissions.

The role then appears wherever you add users. Tenants see the tenant roles on their **Roles** page but cannot change them. A role's name cannot be changed, and a role cannot be deleted while someone holds it.

Only a system administrator can give any role. Anyone else who manages users can give only roles whose permissions they hold themselves.

## API tokens

An API token lets a script, the CLI or Terraform call the API as you, with your roles.

1. In either portal, open **API tokens** and choose **New token**.
2. Copy the token. It is shown once.
3. Send it with each request:

   ```bash
   curl -H "Authorization: Bearer $MUXON_TOKEN" "$MUXON_URL/api/v1/tenants"
   ```

A token expires after at most one year (90 days by default). Revoke it on the same page. System administrators can see and revoke everyone's tokens. A token stops working when its owner loses the role, or within a minute of the account being disabled or deleted in Keycloak. A token cannot create or revoke tokens.

For automation that should be limited to one tenant, use a [service account](#service-accounts).
