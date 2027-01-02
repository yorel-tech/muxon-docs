---
title: Blueprints
audience: user
---

# Blueprints

A blueprint describes a set of VMs in YAML. Deploying it creates a stack with all of
those VMs. The person who deploys it fills in a form with the inputs that the blueprint asks for.

## Who can do what

| Role | Read | Create, edit and delete | Deploy |
|---|---|---|---|
| Tenant administrator | yes | yes | yes |
| Workload operator | yes | no | yes |
| Workload user | yes | no | no |

## Create a blueprint

1. In the tenant console, open **Compute > Blueprints** and choose **Create blueprint**.
2. Enter a name, and change the example to describe your VMs.
3. Choose **Create**. Muxon checks the definition and names the field or line that needs a change.

Editing or deleting a blueprint does not change stacks that were deployed from it.

## Deploy a blueprint

1. Choose **Deploy** next to the blueprint.
2. Pick the datacenter, enter a name for the stack, and fill in the inputs.
3. Choose **Deploy**.

Muxon first checks all the VMs together: quota, storage classes, subnet access and names. If one check
fails, it creates nothing. After that it creates the VMs at the same time. If a VM cannot be started,
the others go on, and the result shows which one to delete and try again.

## Published blueprints (Enterprise)

In Muxon Enterprise, the list **Published blueprints** at the top of the page has blueprints that the platform team or your tenant administrators [publish](../admin-guide/published-blueprints.md). You deploy them the same way. Some inputs appear only when another one has a certain value. You always get the newest version, and the page of the stack shows which one it was.

The blueprint can rule out some actions on its VMs, such as resizing. They are then turned off, and the page of the VM names them. Ask the publisher of the blueprint if you need one.

## Example

```yaml
formatVersion: 1

inputs:
  servers:
    type: integer
    title: Number of web servers
    default: 2
    minimum: 1
    maximum: 5
  size:
    type: profile
    title: Compute profile
  network:
    type: subnet
    title: Subnet
  admin-password:
    type: string
    title: Password of the admin user
    secret: true

resources:
  web:
    type: vm
    count: ${input.servers}
    template: ubuntu-24.04
    profile: ${input.size}
    networks:
      - subnet: ${input.network}
        securityGroups: [web]
    customization:
      osFamily: linux
      linux:
        users:
          - name: admin
            password: ${input.admin-password}
  database:
    type: vm
    template: ubuntu-24.04
    cpus: 4
    memoryMb: 8192
    disks:
      - sizeGb: 200
        storageClass: fast-ssd
    networks:
      - subnet: ${input.network}
```

Deployed as stack `shop` with two web servers, this creates `shop-web-1`, `shop-web-2` and
`shop-database`.

## Inputs

| Field | Meaning |
|---|---|
| `type` | `string`, `integer`, `boolean`, `subnet`, `template` or `profile`. Required. |
| `title`, `description` | Text in the deploy form. |
| `default` | Used when no value is given. An input without a default is required. |
| `options` | The only values allowed. |
| `minimum`, `maximum` | Limits of an `integer`. |
| `minLength`, `maxLength` | Limits for the length of a `string`. |
| `pattern` | Expression in [RE2 syntax](https://github.com/google/re2/wiki/Syntax) that a whole `string` must match, such as `[0-9]{4}`. |
| `secret` | `true` for a password. Muxon does not store the value with the blueprint or the stack. |

A password must come from a secret input, and a secret input can be used only for a password in
`customization`.

If a field takes only certain values, such as `os.type`, give the `string` input for it `options`.

## VM fields

| Field | Meaning |
|---|---|
| `type` | `vm`. Required. |
| `count` | Number of VMs. The default is 1. |
| `name` | The default is `<stack>-<resource>`. |
| `description`, `tags` | As in **Create VM**. |
| `template` | VM template. A VM needs a template or at least one disk. |
| `profile` | Compute profile. |
| `cpus`, `memoryMb` | Size, instead of or on top of the profile. |
| `storageClass` | Storage class of disks that do not name their own. Without it they get the default of the datacenter. |
| `disks` | List of `sizeGb` and `storageClass`. |
| `networks` | List of `subnet` and `securityGroups`. The first is the primary network. |
| `placementGroup`, `cpuType`, `devices` | Which VMs stay apart or together (needs three servers), and the CPU and devices that they get (USB devices in every edition, GPUs and `cpuType` in Enterprise). See [Placement groups](placement-groups.md#blueprints). |
| `moveWhileRunning` | `false` if the VM must not [move to another server while it runs](manage-vm.md#moves-to-another-server). |
| `os` | `type`, `distribution` and `version`. |
| `customization` | First-boot settings, as in the VM API. See [Guest customization](guest-customization.md). |

Subnets, security groups, templates and profiles are given by name or ID. If two VPCs have a subnet with
the same name, write `<vpc>/<subnet>`. The subnets must exist; a blueprint does not create networks.

A field can use these values:

| Text | Becomes |
|---|---|
| `${input.<name>}` | The value of an input |
| `${stack.name}` | The name of the stack |
| `${count.index}` | The number of the VM in its resource, from 0 |

Other text such as `${HOME}` stays as it is, so scripts can use it.

One deployment can create up to 50 VMs, and a definition can have up to 64 KB.

## Using the API

```bash
curl -X POST "$MUXON_URL/api/v1/tenants/$TENANT_ID/blueprints/$BLUEPRINT_ID/deploy" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{
    "tenantDatacenterGrantId": "'"$GRANT_ID"'",
    "stackName": "shop",
    "inputs": {"servers": 2, "size": "Small", "network": "prod/web", "admin-password": "'"$PASSWORD"'"}
  }'
```

The answer has the ID of the stack, and the ID, name and job of each VM.
