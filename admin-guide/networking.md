---
title: Networking
audience: admin
---

# Networking

This guide takes a datacenter on Proxmox from your company network to a VM that people reach by a name. As an example, your router is `192.168.1.1`, your network is `192.168.1.0/24`, and you keep `192.168.1.50` to `192.168.1.99` for Muxon.

You need the role of a system administrator. Before you start, take the addresses that you give to Muxon out of the DHCP range of your router.

## 1. Network between the nodes

Under **Networking > Provider networks**, choose **Add provider network** for tenant subnets, and keep **A new VXLAN zone, created by Muxon**. Enter the bridge over which the nodes reach each other, for example `vmbr0`. Each node needs an IPv4 address on it. Your switches do not change.

Muxon creates the zone and a firewall rule for UDP port 4789 between the nodes, and keeps the list of nodes up to date. A zone that you made yourself stays possible.

## 2. Edge node

The edge node is a small VM that connects the networks of tenants to yours. Under **Networking > Edge nodes**, choose **Create edge node**:

| Field | Example | Meaning |
|---|---|---|
| Node, Storage | `pve1`, `local-lvm` | Where the VM runs |
| Management bridge | `vmbr0` | Muxon reaches the VM over it |
| Address of the edge VM | `192.168.1.10/24` | A free address outside your pools |
| Gateway | `192.168.1.1` | Your router |
| Public bridge | `vmbr0` | The network with the public addresses. It can be the same bridge. |
| Upstream router | `192.168.1.1` | Your router |
| Network of the public bridge | `192.168.1.0/24` | Lets machines of your network reach floating IPs |
| Outbound address | `192.168.1.11` | Optional. VMs without a public IP share it to reach your network and the internet. |

The node becomes **Active** by itself. The datacenter can have one edge node.

Creating one needs a release of Muxon that contains the edge image, a storage on the node with the content type **Import** (usually `local`), and a provider connection with a user name and password, which the uploads need. With a VM of your own, choose **Register an existing VM** instead.

### Keep it up to date

- **Update** appears when your release of Muxon has a newer edge image. Muxon replaces the VM and keeps its addresses.
- **Recreate** does the same at any time, also on another node when the node of the VM has failed.
- Both interrupt floating IPs, load balancers, VPN tunnels and traffic between subnets until the new VM has taken over. If the new VM does not work, the old one comes back.
- Muxon renews the certificates itself. The alerts **Edge node is not answering** and **Certificate of an edge node ends soon** tell you when something is wrong.
- **Delete** is possible when no VPC uses the node.

Do not change the VM in Proxmox. You can move it to another node there.

## 3. Public addresses and tenants

1. Under **Networking > Public IP pools**, choose **Add pool** for `192.168.1.0/24`, limited to `192.168.1.50` to `192.168.1.99`.
2. Give a tenant some of these addresses, for example `192.168.1.50` to `192.168.1.54` for the tenant `demos`.

A tenant gets floating IPs only from its own addresses. Muxon never gives out the address of your router, of the edge node or of a cluster node. The page of a tenant shows its addresses and limits on the **Network** tab, and there you can also forbid that its VPCs reach external networks.

## 4. The tenant: VPC, VM and load balancer

As a user of the tenant:

1. Create a VPC with a subnet, for example `10.0.1.0/24`, and open its **Gateways** tab to create an internet gateway. Add a route `0.0.0.0/0` to it.
2. Create a VM on the subnet. Keep **Automatic**, or enter a **Static** address. Allow the ports of your application in its security group.
3. Under **Floating IPs**, allocate an address. Attach it to the VM, or create a load balancer with it for one or more VMs.

Nobody outside reaches a VM without a public address. If its VMs only need to reach out, for example for updates, turn on **VMs can reach external networks** in the VPC.

## 5. The name in your DNS server

In your DNS server, point the name at the floating IP. In AdGuard Home this is **Filters > DNS rewrites**: add `app.example.lan` with the answer `192.168.1.50`. Machines of your network then reach the VM by that name.

## Problems

| What you see | What to check |
|---|---|
| The edge node stays **Waiting for the agent** or shows an error | Muxon reaches the address of the edge VM on TCP port 7443, and the VM runs in Proxmox |
| A VPC says that traffic is not available | There is an active edge node, and it has a free network card |
| Machines of your network cannot connect, others can | **Network of the public bridge** is set on the edge node |
| A VM cannot be reached | The security group of the VM allows the port, and the subnet has a route to the gateway |

## Allow site-to-site VPN

A tenant can connect a VPC to a remote site with one IPsec tunnel. Before that, a system administrator does two things:

1. Set `vpnSupported` in the network capabilities of the datacenter: `PUT /api/v1/datacenters/{datacenterId}/network-capabilities`.
2. Set `vpnAllowed` in the network policy of the tenant: `PUT /api/v1/admin/tenants/{tenantId}/network-policy`.

Both requests change only the fields that you send. An edge node that Muxon created has strongSwan. On a VM of your own, install it as described in `dev-docs/providers/edge-agent.md` of `muxon-core`, under "VPN tunnels".
