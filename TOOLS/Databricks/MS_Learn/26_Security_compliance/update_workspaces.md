---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/update_workspaces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/update-workspaces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update workspace network configuration

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/update-workspaces)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to update network configurations for a Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/update-workspaces](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/update-workspaces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page provides step-by-step instructions for updating the virtual network (VNet) configuration of an existing an Azure Databricks workspace. This allows you to migrate a workspace from a Azure Databricks-managed VNet to your own VNet, a process known as VNet injection, or to modify the VNet configuration of an existing VNet-injected workspace.

## Why migrate your workspace to a VNet injection deployment

Migrating your workspace to a VNet injection deployment provides critical network customization and security capabilities:

- **Full network control**: Define custom routing, firewall rules, and connectivity to on-premises networks using services like Azure ExpressRoute.
- **Enhanced security**: Implement advanced security features like network security groups (NSGs) and restrict outbound traffic according to your organization's policies.
- **Flexible IP addressing**: Control the VNet and subnet IP address ranges to avoid conflicts within your corporate network.

## Prerequisites

- Verify that your workspace is not configured with Azure Load Balancer. If this applies to your workspace, contact your account team for assistance.
- To prevent disruption, terminate all running clusters and jobs in the workspace. You can restart them after the update is complete.

Important

If you disable public network access for the migrated workspace, complete the migration in two separate steps:

1. Set **Allow Public Network Access** to **Enabled**.
2. After the workspace is migrated and fully operational, disable public network access.

## Video walkthrough

This video demonstrates how to update your workspace network configuration to use VNet injection (21 minutes).

## Migrate from a managed VNet to VNet injection

Follow these steps to convert a workspace deployed in a an Azure Databricks-managed VNet into a VNet-injected workspace within your own VNet.

This implementation method uses an ARM template with a NAT gateway. For instructions to use the Azure Portal UI instead, see
[Upgrade Managed Workspace to VNet Injected Workspace](https://community.databricks.com/t5/product-platform-updates/azure-databricks-upgrade-managed-workspace-to-vnet-injected/ba-p/130655).

### Create a network security group (NSG)

1. In the Azure portal, search for and select **Deploy a custom template**.
2. Click **Build your own template in the editor**.
3. Paste the following ARM template into the editor and click **Save**.

   ```json
   {
     "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
     "contentVersion": "1.0.0.0",
     "parameters": {
       "location": {
         "type": "string",
         "defaultValue": "[resourceGroup().location]",
         "metadata": { "description": "Location for all resources." }
       },
       "NSGName": {
         "type": "string",
         "defaultValue": "databricks-nsg-01",
         "metadata": { "description": "The name for the Network Security Group." }
       }
     },
     "resources": [
       {
         "apiVersion": "2020-05-01",
         "type": "Microsoft.Network/networkSecurityGroups",
         "name": "[parameters('NSGName')]",
         "location": "[parameters('location')]"
       }
     ],
     "outputs": {
       "existingNSGId": {
         "type": "string",
         "value": "[resourceId('Microsoft.Network/networkSecurityGroups', parameters('NSGName'))]"
       }
     }
   }
   ```
4. On the **Basics** tab, configure the following parameters:

   - **Subscription**: Select the subscription containing your workspace.
   - **Resource group**: Select the same resource group as your workspace, not the managed resource group.
   - **Location**: Ensure this matches your workspace's region.
5. Click **Review + create**, and then **Create**. Make a note of the `existingNSGId` from the deployment outputs.

### Create a new VNet

This template deploys a VNet with private and public subnets and a NAT gateway for outbound connectivity. You must configure both the VNet parameters and the NAT gateway parameters.

1. Go back to **Deploy a custom template**.
2. In the template search box, find the Azure Quickstart template `databricks-vnet-for-vnet-injection-with-nat-gateway`.
3. Click **Select template**.
4. On the **Basics** tab, configure the following parameters:
   - **Subscription:** Select the subscription containing your workspace.
   - **Resource group:** Select the same resource group as your workspace.
   - **NSG ID:** Paste the resource ID of the NSG you created in the Create a network security group (NSG) step.
   - **VNet Name:** Provide a unique name for your new VNet.
   - **VNet CIDR**, **Private Subnet CIDR**, **Public Subnet CIDR:** Define the address ranges. Ensure they are large enough for your workspace needs.
   - **NAT Gateway Name:** Provide a name for the new NAT gateway.
   - **Public IP Name:** Provide a name for the public IP address associated with the NAT gateway.
5. Click **Review + create**, and then **Create**.

Note

Ensure the **VNet Name** is unique within the resource group. The ARM template deletes and recreates the VNet rather than modifying an existing one. If the name already exists and the VNet already contains subnets, the deployment fails.

### Update the workspace

1. In the Azure portal, go to your Azure Databricks workspace.
2. In the left sidebar, under **Automation**, click **Export template**.
3. Wait until the template finishes loading, then click **Deploy**.
4. On the custom deployment page, click **Edit template**.
5. In the editor, make the following changes:

   - Set the `apiVersion` to `2026-01-01`.
   - Remove the following parameters from the `properties` section if they exist:
     - `vnetAddressPrefix`
     - `natGatewayName`
     - `publicIpName`
   - Add the following parameters to `resources.properties.parameters`, replacing the placeholder values with your new VNet and subnet names from the Create a new VNet step.

   ```json
   {
     "customPrivateSubnetName": {
       "value": "your-private-subnet-name"
     },
     "customPublicSubnetName": {
       "value": "your-public-subnet-name"
     },
     "customVirtualNetworkId": {
       "value": "/subscriptions/<your-subscription-id>/resourceGroups/<your-resource-group>/providers/Microsoft.Network/virtualNetworks/<your-vnet-name>"
     }
   }
   ```
6. Click **Save**.

Note

See  [Replace existing subnets in a VNet-injected workspace](#replace) to add subnets after deployment, such as to enable private endpoints.

## Move a VNet-injected workspace to a new VNet

Follow each step in  [Migrate from a managed VNet to VNet injection](#migrate) to move an existing VNet-injected workspace to a new VNet.

Note

If your workspace uses a **back-end Private Link connection**, it is tied to the old VNet. After migrating to the new VNet, the old Private Link connection breaks. You must manually delete the old private endpoint and its corresponding Private DNS zone before creating a new Private Link connection for the new VNet.

## Replace existing subnets in a VNet-injected workspace

Use the following steps to replace the existing subnet with a new subnet in a VNet-injected workspace.

### Create a new subnet

1. In the Azure portal, go to your workspace page and click the VNet link.
2. In the VNet page, click **Subnets** in the left sidebar.
3. Click **+ Subnet** to create a new subnet.
4. Update the **Name** and **IPv4** fields based on your needs.
5. Click **Add** to create the subnet.

### Update the workspace

1. Follow the instructions in [Update the workspace](#update) to edit the workspace template.
2. Change the `apiVersion` to `2026-01-01`.
3. Update one or both of the following fields with your new subnet names:
   - `customPrivateSubnetName`
   - `customPublicSubnetName`
4. Ensure all other fields remain unchanged.
5. Click **Save** to apply the changes.

## Test validation

After completing any workspace network configuration update, use the following test matrix to confirm your workspace operates as expected:

| Test | Steps |
| --- | --- |
| New clusters work as expected | Create a new cluster and run a job |
| Existing clusters work as expected | Run a job with a cluster that was created before the update |

Note

Most changes take effect within fifteen minutes. Wait for the workspace to return to **Active** status before running validation tests.

Note

Terraform is not supported.
