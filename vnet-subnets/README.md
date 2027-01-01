[← All Azure projects](../)

# Azure VNet and Subnet Configuration

**Status — Planned**

I’ll build separate virtual networks for simulated production and development environments in Azure. The design leaves room for a firewall in Prod so I can add it later without changing the VM subnets.

## Address plan

| Virtual network | Address space | Subnet | Subnet range |
| --- | --- | --- | --- |
| `vnet-prod` | `10.10.0.0/16` | `snet-prod` | `10.10.1.0/24` |
| `vnet-prod` | `10.10.0.0/16` | `AzureFirewallSubnet` | `10.10.2.0/26` |
| `vnet-prod` | `10.10.0.0/16` | `AzureFirewallManagementSubnet` | `10.10.2.64/26` |
| `vnet-dev` | `10.20.0.0/16` | `snet-dev` | `10.20.1.0/24` |

## What I’ll verify

- Each subnet fits within its virtual network and the ranges do not overlap.
- Prod has three subnets and Dev has one.
- Both VM subnets have default outbound access disabled.

[← Previous project — Windows Server 2025](../How%20to%20Deploy%20VM%20Windows%20Server%20in%20Azure%20Cloud/) · [Next project — Azure VNet Peering →](../vnet-peering/)
