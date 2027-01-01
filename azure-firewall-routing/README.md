[← All Azure projects](../)

# Azure Firewall and Route Tables

**Status — Planned**

I’ll use [the two peered networks](../vnet-peering/) to test whether one firewall can give Prod and Dev different access to the same website.

## Routing plan

I’ll deploy Azure Firewall Basic in `vnet-prod` and add a `0.0.0.0/0` route with the firewall’s private IP as the next hop. I’ll associate the route table only with `snet-prod` and `snet-dev`. I’ll check the effective routes on both VM network interfaces to confirm that traffic between the two private networks still uses peering.

## Web access tests

| HTTPS request | First policy | After adding the Prod rule |
| --- | --- | --- |
| Dev to `example.com` | Allow | Allow |
| Prod to `example.com` | Deny | Allow |
| Either VM to `example.org` | Deny | Deny |

I’ll match each request to its source IP, hostname and action in the Azure Firewall application rule logs. After saving the results, I’ll remove the disposable lab resources to stop ongoing charges.

[← Previous project — Azure VNet Peering](../vnet-peering/) · [All Azure projects](../)
