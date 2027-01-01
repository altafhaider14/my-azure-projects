[← All Azure projects](../)

# Azure VNet Peering

**Status — Planned**

Can Prod connect to Dev while Dev is blocked from starting a connection back to Prod? I’ll peer the [two virtual networks](../vnet-subnets/) and deploy one Ubuntu VM in each, both without public IPs.

## Connectivity test plan

I’ll check that both peering links show **Connected**, confirm that SSH is listening on each VM, then test new connections on TCP port `22`.

| Test | Expected result |
| --- | --- |
| Block new inbound connections from the other network on both subnet security groups. | Neither VM can start an SSH connection to the other. |
| Add a higher-priority rule on Dev allowing only the Prod VM’s private IP to reach the Dev VM on port `22`. | Prod receives an SSH greeting from Dev. |
| Start a fresh connection from Dev to Prod. | The Prod security group still blocks it. |

I’ll use Network Watcher’s **IP flow verify** to identify the matching rule and compare that decision with each connection test.

[← Previous project — VNets and subnets](../vnet-subnets/) · [Next project — Azure Firewall and Route Tables →](../azure-firewall-routing/)
