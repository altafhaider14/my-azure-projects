[← All Azure projects](../)

# Windows Server 2025 VM Deployment

I deployed `VMDEV01` in UAE North and connected to it from my Windows PC using Remote Desktop. The diagram shows how a network security group on the VM’s network interface controls access.

[Watch on YouTube](https://www.youtube.com/watch?v=cAg9qyG7gxc) · [View all 56 screenshots](./screenshots/) · [Open PDF](./VMDEV01.pdf) · [Original Word document](./VMDEV01.docx) · [Architecture diagram](./architecture.png) · [ARM template](./azuredeploy.json)

> **RDP access**  
> When following the original walkthrough, keep public inbound ports closed until you add a rule allowing TCP port `3389` only from your network’s public IPv4 address with `/32`. Use the VM’s public IP as the destination in Remote Desktop.

## Original walkthrough

![Page 1 of 2. Network architecture, Windows Server image, administrator account, Remote Desktop settings and OS disk.](./page-1.png)

![Page 2 of 2. Networking, updates, monitoring, tags, Remote Desktop sign-in and cleanup.](./page-2.png)

## Optional deployment template

The [Azure Resource Manager template](./azuredeploy.json) adds Trusted Launch and restricts RDP during deployment. The original walkthrough uses Standard security. The template has been checked locally and has not been tested in Azure.

1. In the [Azure portal](https://portal.azure.com/), search for **Deploy a custom template**. Choose **Build your own template in the editor**, paste the JSON and save it.
2. Use a new lab resource group in UAE North. Enter the client’s public IPv4 address without the suffix. The template adds `/32`. Enter a new administrator name and a unique password in the portal.
3. Check the VM size, availability and estimated cost before deploying. The VM, disk and public IP can incur charges.

## Access checks

Use **Network Watcher → IP flow verify** to check inbound TCP traffic to the VM’s private IP on port `3389`. Use remote port `60000` for both checks.

| Test | Expected result with the template |
| --- | --- |
| Use the approved client’s public IP as the remote IP | `Allow-RDP-MyIP` allows the connection. |
| Change the remote IP to `203.0.113.50` for the simulation | `Deny-Other-RDP` blocks the connection. |
| Sign in from the approved network and run `hostname` on the VM | Windows returns `VMDEV01`. |

After testing, confirm that the resource group contains only disposable lab resources before deleting it. Check that the VM, disk and public IP are gone.

[← All Azure projects](../) · [Next project — Azure VNet and Subnet Configuration →](../vnet-subnets/)
