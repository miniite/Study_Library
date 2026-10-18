---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/vnet_inject/03_Deploy_and_verify_a_workspace_in_y"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy Azure Databricks in your Azure virtual network (VNet injection) - Deploy and verify a workspace in your VNet

[← VNet configuration](<02_VNet_configuration.md>) · [Stable egress IP addresses →](<04_Stable_egress_IP_addresses.md>) · section 3/5 of [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to deploy Azure Databricks in your Azure Virtual Network, also known as VNet injection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Create a workspace

Create a workspace in the Azure portal and deploy it to your VNet.

1. In the Azure portal, select **+ Create a resource > Analytics > Azure Databricks** or search for Azure Databricks.
2. In the **Networking** tab, select your VNet.

   Important

   If the VNet doesn't appear, verify that the workspace and VNet are in the same Azure region.
3. Configure subnets with CIDR ranges up to `/26` (maximum 80 characters for names):

   - **Existing subnets**: Enter exact subnet names and matching IP ranges
   - **New subnets**: Enter new names and IP ranges within your VNet's address space

   Note

   Subnet CIDR ranges cannot be changed after deployment. Azure Databricks automatically configures NSG rules and subnet delegation to `Microsoft.Databricks/workspaces`.
4. Click **Create** to deploy the workspace.

### Verify workspace deployment

1. Go to the Azure portal and navigate to your Azure Databricks workspace resource.
2. On the **Overview** page, verify the following:

   - The workspace is in a healthy state (not failed).
   - The resource group and managed resource group are listed.
   - Virtual network peering is disabled (this is expected for VNet injection).

The managed resource group isn't modifiable, and can't be used to create virtual machines. Create virtual machines in the resource group you manage.

### Verify network security group configuration

1. In the Azure portal, navigate to your VNet.
2. Click **Subnets** under **Settings**.
3. Verify both the container subnet and host subnet have:

   - A network security group attached
   - Delegation to `Microsoft.Databricks/workspaces`
4. Click the network security group and verify that the required inbound and outbound rules are configured. For the expected rules, see [Network security group rules reference](<_index.md>).

### Create a cluster

After you create your workspace, create a classic compute cluster to verify that your VNet injection is working properly.

1. Go to your Azure Databricks workspace and click **Launch Workspace** on the **Overview** page.
2. Click ![compute icon](<../../_media/compute_icon_ab0f0a_621374.png>) **Compute** in the sidebar.
3. On the Compute page, click **Create Cluster**.
4. Enter a cluster name, leave the remaining values in their default state, and click **Create Cluster**.

Once the cluster runs, the managed resource group contains new virtual machines, disks, IP addresses, and network interfaces. A network interface is created in each of the public and private subnets with IP addresses.

### Verify cluster network configuration

1. In your Azure Databricks workspace, go to the managed resource group in the Azure portal.
2. Verify the following resources exist:

   - Virtual machines for the cluster nodes
   - Disks attached to the virtual machines
   - IP addresses for the cluster nodes
   - Network interfaces in both the public and private subnets
3. In your Azure Databricks workspace, click the cluster you created.
4. Navigate to the **Spark UI** and click the **Executors** tab.
5. Verify that the addresses for the driver and the executors are in the private subnet range. For example, if your private subnet is `10.179.0.0/18`, the driver might be `10.179.0.6` and executors might be `10.179.0.4` and `10.179.0.5`. Your IP addresses might be different.
