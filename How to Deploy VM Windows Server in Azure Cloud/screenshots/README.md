[← Windows Server 2025 project](../)

# Deploying a Windows Server 2025 VM in Azure

I created **VMDEV01** in **UAE North**, connected through Remote Desktop and started removing the lab resources. These 56 screenshots follow the original 8-minute recording. Expand a section to see the steps. Select an image to open it at full size.

> **RDP access**
> The opening diagram shows access from one IP address. In screenshots 13, 24 and 32, Azure warns that the recorded settings allow RDP from all IP addresses. For this lab, restrict inbound TCP port 3389 to your own public IPv4 address with a /32 rule before connecting.

The times refer to the original recording. Dark bars cover identifying details, including account names, connection addresses and subscription information. The prices shown are estimates from the recording.

<details open>
<summary><strong>01–07 · Lab design and setup</strong></summary>

### 01 · Lab network diagram · 00:12

The planned route from a Windows PC to VMDEV01 uses a public IP and a network security group that permits RDP from one IP.

[![Lab network diagram](./01-lab-network-diagram.png)](./01-lab-network-diagram.png)

### 02 · Azure portal home · 00:41

The Azure portal home page includes a shortcut to create a resource.

[![Azure portal home](./02-azure-portal-home.png)](./02-azure-portal-home.png)

### 03 · Find Virtual machines · 00:47

The portal search menu shows “virtual machine” in the search history and Virtual machines under recent services.

[![Find Virtual machines](./03-find-virtual-machines.png)](./03-find-virtual-machines.png)

### 04 · Virtual machines list · 00:50

There are no VMs in this view yet. The Create button opens the deployment options.

[![Virtual machines list](./04-virtual-machines-list.png)](./04-virtual-machines-list.png)

### 05 · Create a virtual machine · 00:51

Choose Virtual machine from the Create menu to start a single server.

[![Create a virtual machine](./05-create-a-virtual-machine.png)](./05-create-a-virtual-machine.png)

### 06 · Project details · 00:59

The Basics tab links the VM to a subscription. Create new opens the resource group dialog.

[![Project details](./06-project-details.png)](./06-project-details.png)

### 07 · New resource group · 01:06

The new resource group is named rgdevteam. It will hold the VM and the related lab resources.

[![New resource group](./07-new-resource-group.png)](./07-new-resource-group.png)

</details>

<details>
<summary><strong>08–13 · Windows Server settings</strong></summary>

### 08 · VM name and region · 01:20

The server is named VMDEV01. The selected instance count is Single VM and the region is UAE North.

[![VM name and region](./08-vm-name-and-region.png)](./08-vm-name-and-region.png)

### 09 · Availability options · 01:29

Azure lists the choices for redundancy. This lab uses “No infrastructure redundancy required” on the next screen.

[![Availability options](./09-availability-options.png)](./09-availability-options.png)

### 10 · Windows Server image · 01:41

Windows Server 2025 Datacenter, x64 Gen2, is selected with Standard security. Azure flags the initial size as unavailable.

[![Windows Server image](./10-windows-server-image.png)](./10-windows-server-image.png)

### 11 · Choose a VM size · 01:59

The highlighted D2alds_v6 size has 2 virtual CPUs and 4 GiB of memory. Prices in the recording are estimates from the time of the lab.

[![Choose a VM size](./11-choose-a-vm-size.png)](./11-choose-a-vm-size.png)

### 12 · Administrator account · 02:06

The Basics tab shows Standard_D2alds_v6 above the local administrator username and password fields.

[![Administrator account](./12-administrator-account.png)](./12-administrator-account.png)

### 13 · RDP inbound rule · 02:34

Azure warns that allowing RDP on port 3389 here opens access to all IP addresses. The diagram shows a more restrictive rule.

[![RDP inbound rule](./13-rdp-inbound-rule.png)](./13-rdp-inbound-rule.png)

</details>

<details>
<summary><strong>14–17 · Storage</strong></summary>

### 14 · Disk encryption · 02:38

The Disks tab shows the default disk encryption information. Encryption at host is unavailable for this subscription.

[![Disk encryption](./14-disk-encryption.png)](./14-disk-encryption.png)

### 15 · OS disk types · 02:46

The disk menu lists solid-state and hard disk options. The lab switches from Premium SSD to Standard SSD.

[![OS disk types](./15-os-disk-types.png)](./15-os-disk-types.png)

### 16 · Standard SSD settings · 02:57

The OS disk uses the 127 GiB image default, Standard SSD and a platform-managed key. Delete with VM is checked.

[![Standard SSD settings](./16-standard-ssd-settings.png)](./16-standard-ssd-settings.png)

### 17 · Data disks and placement · 03:00

The VM has no additional data disks. The ephemeral OS disk setting remains at None.

[![Data disks and placement](./17-data-disks-and-placement.png)](./17-data-disks-and-placement.png)

</details>

<details>
<summary><strong>18–25 · Virtual network and subnet</strong></summary>

### 18 · Default network settings · 03:04

The Networking tab proposes a virtual network and subnet. Edit virtual network opens the address settings.

[![Default network settings](./18-default-network-settings.png)](./18-default-network-settings.png)

### 19 · Original address space · 03:08

Azure suggests 172.16.0.0/16. The network name is selected for editing.

[![Original address space](./19-original-address-space.png)](./19-original-address-space.png)

### 20 · Change the network range · 03:33

The new name is vnetdev and the range is 10.0.0.0/16. The original subnet is flagged because it still uses the previous range.

[![Change the network range](./20-change-the-network-range.png)](./20-change-the-network-range.png)

### 21 · Edit subnetdev · 03:48

The subnet editor now shows subnetdev with a starting address of 10.0.0.0 and a /24 prefix inside the new network.

[![Edit subnetdev](./21-edit-subnetdev.png)](./21-edit-subnetdev.png)

### 22 · Save the virtual network · 03:51

The updated network contains subnetdev at 10.0.0.0/24. Save applies the changes to the VM configuration.

[![Save the virtual network](./22-save-the-virtual-network.png)](./22-save-the-virtual-network.png)

### 23 · Network interface and public IP · 03:53

The wizard shows vnetdev and subnetdev. It names the new public IP resource VMDEV01-ip, while the opening diagram calls it pip-dev.

[![Network interface and public IP](./23-network-interface-and-public-ip.png)](./23-network-interface-and-public-ip.png)

### 24 · Network security group · 03:59

The NIC uses a Basic network security group. The portal repeats its warning about allowing RDP from all IP addresses.

[![Network security group](./24-network-security-group.png)](./24-network-security-group.png)

### 25 · Load balancing · 04:02

The recording leaves load balancing set to None. The option to delete the public IP and NIC with the VM is unchecked.

[![Load balancing](./25-load-balancing.png)](./25-load-balancing.png)

</details>

<details>
<summary><strong>26–31 · Management and monitoring</strong></summary>

### 26 · Identity and management · 04:04

The Management tab shows system-assigned managed identity and Microsoft Entra ID login both turned off.

[![Identity and management](./26-identity-and-management.png)](./26-identity-and-management.png)

### 27 · Guest OS updates · 04:08

The patch setting is Automatic by OS (Windows Automatic Updates). Auto-shutdown and disaster recovery remain off.

[![Guest OS updates](./27-guest-os-updates.png)](./27-guest-os-updates.png)

### 28 · Boot diagnostics · 04:21

Boot diagnostics uses a managed storage account. Recommended alerts and application health monitoring are off.

[![Boot diagnostics](./28-boot-diagnostics.png)](./28-boot-diagnostics.png)

### 29 · Extensions and custom data · 04:27

The Advanced tab shows the options for extensions, VM applications and custom data. No startup script is entered.

[![Extensions and custom data](./29-extensions-and-custom-data.png)](./29-extensions-and-custom-data.png)

### 30 · Performance and capacity · 04:32

The selected size requires NVMe. Capacity reservations remain set to None.

[![Performance and capacity](./30-performance-and-capacity.png)](./30-performance-and-capacity.png)

### 31 · Resource tags · 04:54

The owner tag has the value devteam. The wizard applies it to all resources.

[![Resource tags](./31-resource-tags.png)](./31-resource-tags.png)

</details>

<details>
<summary><strong>32–38 · Deployment</strong></summary>

### 32 · Review the configuration · 05:04

The summary lists the region, image, VM size and Standard SSD. It also warns that the RDP port is open to the internet.

[![Review the configuration](./32-review-the-configuration.png)](./32-review-the-configuration.png)

### 33 · Start deployment · 05:07

The recording shows the estimated price and terms above the settings, with the pointer on Create.

[![Start deployment](./33-start-deployment.png)](./33-start-deployment.png)

### 34 · Deployment in progress · 05:20

Azure has created the network security group VMDEV01-nsg. The deployment is still in progress.

[![Deployment in progress](./34-deployment-in-progress.png)](./34-deployment-in-progress.png)

### 35 · Deployment complete · 05:23

Azure confirms that deployment has finished. Go to resource opens the new virtual machine.

[![Deployment complete](./35-deployment-complete.png)](./35-deployment-complete.png)

### 36 · VM running in UAE North · 05:28

The VM status is Running. A separate warning says the virtual machine agent is not ready.

[![VM running in UAE North](./36-vm-running-in-uae-north.png)](./36-vm-running-in-uae-north.png)

### 37 · Image and disk details · 05:32

The source image is Windows Server 2025 Datacenter Gen2. The properties also show Standard security and the OS disk.

[![Image and disk details](./37-image-and-disk-details.png)](./37-image-and-disk-details.png)

### 38 · Verify the VM properties · 05:36

The properties show a Generation 2 Windows VM with 2 CPUs and 4 GiB of RAM, connected to vnetdev and subnetdev.

[![Verify the VM properties](./38-verify-the-vm-properties.png)](./38-verify-the-vm-properties.png)

</details>

<details>
<summary><strong>39–44 · Remote Desktop</strong></summary>

### 39 · Connect menu · 05:38

The Connect menu on the VM overview opens the available connection methods.

[![Connect menu](./39-connect-menu.png)](./39-connect-menu.png)

### 40 · Native RDP settings · 05:43

The Native RDP panel shows the source, destination and port 3389. Select “Download RDP file” to save the connection settings.

[![Native RDP settings](./40-native-rdp-settings.png)](./40-native-rdp-settings.png)

### 41 · RDP download complete · 05:44

The browser confirms that the RDP file for VMDEV01 has finished downloading.

[![RDP download complete](./41-rdp-download-complete.png)](./41-rdp-download-complete.png)

### 42 · Remote connection warning · 05:48

Remote Desktop cannot verify the publisher. Check the file source and the destination before connecting.

[![Remote connection warning](./42-remote-connection-warning.png)](./42-remote-connection-warning.png)

### 43 · Windows credentials · 05:51

Windows Security prompts for the local administrator credentials. The account name and password field are covered.

[![Windows credentials](./43-windows-credentials.png)](./43-windows-credentials.png)

### 44 · Certificate warning · 06:00

Windows does not trust the certificate. Verify the remote computer’s identity through a trusted channel before proceeding.

[![Certificate warning](./44-certificate-warning.png)](./44-certificate-warning.png)

</details>

<details>
<summary><strong>45–50 · Windows sign-in</strong></summary>

### 45 · Apply user settings · 06:11

The Windows sign-in screen shows that the remote session is applying the user’s settings.

[![Apply user settings](./45-apply-user-settings.png)](./45-apply-user-settings.png)

### 46 · Diagnostic data options · 06:43

The first sign-in presents two choices for sending diagnostic data to Microsoft.

[![Diagnostic data options](./46-diagnostic-data-options.png)](./46-diagnostic-data-options.png)

### 47 · Windows desktop · 06:50

The Windows desktop appears inside the remote session, confirming that sign-in succeeded.

[![Windows desktop](./47-windows-desktop.png)](./47-windows-desktop.png)

### 48 · Start menu · 06:54

The Start menu shows Server Manager, Azure Arc Setup and other tools available on the server.

[![Start menu](./48-start-menu.png)](./48-start-menu.png)

### 49 · Launch Server Manager · 06:59

The Server Manager splash screen appears on the Windows desktop.

[![Launch Server Manager](./49-launch-server-manager.png)](./49-launch-server-manager.png)

### 50 · Server Manager dashboard · 07:20

The dashboard opens with a message about Windows Admin Center and Azure Arc.

[![Server Manager dashboard](./50-server-manager-dashboard.png)](./50-server-manager-dashboard.png)

</details>

<details>
<summary><strong>51–56 · Lab cleanup</strong></summary>

### 51 · Open Resource groups · 07:24

Back in Azure, Resource groups appears in the portal’s Favorites menu.

[![Open Resource groups](./51-open-resource-groups.png)](./51-open-resource-groups.png)

### 52 · Find the lab group · 07:27

The cursor points to rgdevteam. The separate NetworkWatcherRG group is also visible.

[![Find the lab group](./52-find-the-lab-group.png)](./52-find-the-lab-group.png)

### 53 · Check the six resources · 07:45

The lab group contains the VM, public IP, security group, network interface, OS disk and virtual network.

[![Check the six resources](./53-check-the-six-resources.png)](./53-check-the-six-resources.png)

### 54 · Confirm the group name · 07:49

The deletion panel lists six resources. The recording shows rgdevteam entered in the confirmation field.

[![Confirm the group name](./54-confirm-the-group-name.png)](./54-confirm-the-group-name.png)

### 55 · Permanent deletion warning · 07:53

Azure warns that deleting the group and its dependent resources is permanent. Check the list before confirming.

[![Permanent deletion warning](./55-permanent-deletion-warning.png)](./55-permanent-deletion-warning.png)

### 56 · Deletion in progress · 07:58

Azure reports that it is deleting rgdevteam. The recording ends before Azure confirms that deletion has finished.

[![Deletion in progress](./56-deletion-in-progress.png)](./56-deletion-in-progress.png)

</details>

[Back to the project](../)
