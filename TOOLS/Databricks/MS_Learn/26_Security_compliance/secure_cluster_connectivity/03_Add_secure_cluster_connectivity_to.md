---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secure_cluster_connectivity/03_Add_secure_cluster_connectivity_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable secure cluster connectivity - Add secure cluster connectivity to an existing workspace

[← Enable secure cluster connectivity on a new workspace](<02_Enable_secure_cluster_connectivity.md>) · [Egress from workspace subnets →](<04_Egress_from_workspace_subnets.md>) · section 3/4 of [Enable secure cluster connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about secure cluster connectivity, which provides customer VPCs with no open ports and Databricks Runtime cluster nodes with no public IP addresses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can enable secure cluster connectivity on an existing workspace using the Azure portal, an ARM template, or `azurerm` Terraform provider version 3.41.0+. The upgrade requires that the workspace uses [VNet injection](<../vnet_inject/_index.md>).

Important

If you use a firewall or other network configurations to control ingress or egress from the classic compute plane, you might need to update your firewall or network security group rules when enabling secure cluster connectivity for the changes to take effect. For example, using secure cluster connectivity, there is an additional outgoing connection to the control plane, and the incoming connections from the control plane are no longer used.

### Stop all compute resources

Stop all classic compute resources such as clusters, pools, or classic SQL warehouses. Databricks recommends planning the timing of the upgrade for downtime.

### Update the workspace

You can update the workspace using the Azure portal, an ARM template, or Terraform.

#### Use Azure portal

1. Go to your Azure Databricks workspace in the Azure portal.
2. In the left navigation under **Settings**, click **Networking**.
3. In the **Network access** tab, set **Deploy Azure Databricks workspace with Secure Cluster Connectivity (No Public IP)** to **Enabled**.
4. Click **Save**.

The network update might take over 15 minutes to complete.

#### Apply an updated ARM template using Azure portal

Use an ARM template to set the `enableNoPublicIp` parameter to **True** (`true`).

Note

If your managed resource group has a custom name, you must modify the template accordingly. Contact your Azure Databricks account team for more information.

1. Copy the following upgrade ARM template JSON:

   ```json
   {
     "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
     "contentVersion": "1.0.0.0",
     "parameters": {
       "location": {
         "defaultValue": "[resourceGroup().location]",
         "type": "String",
         "metadata": {
           "description": "Location for all resources."
         }
       },
       "workspaceName": {
         "type": "String",
         "metadata": {
           "description": "The name of the Azure Databricks workspace to create."
         }
       },
       "apiVersion": {
         "defaultValue": "2023-02-01",
         "allowedValues": ["2018-04-01", "2020-02-15", "2022-04-01-preview", "2023-02-01"],
         "type": "String",
         "metadata": {
           "description": "2018-03-15 for 'full region isolation control plane' and 2020-02-15 for 'FedRAMP certified' regions"
         }
       },
       "enableNoPublicIp": {
         "defaultValue": true,
         "type": "Bool"
       },
       "pricingTier": {
         "defaultValue": "premium",
         "allowedValues": ["premium", "standard", "trial"],
         "type": "String",
         "metadata": {
           "description": "The pricing tier of workspace."
         }
       },
       "publicNetworkAccess": {
         "type": "string",
         "defaultValue": "Enabled",
         "allowedValues": ["Enabled", "Disabled"],
         "metadata": {
           "description": "Indicates whether public network access is allowed to the workspace - possible values are Enabled or Disabled."
         }
       },
       "requiredNsgRules": {
         "type": "string",
         "defaultValue": "AllRules",
         "allowedValues": ["AllRules", "NoAzureDatabricksRules"],
         "metadata": {
           "description": "Indicates whether to retain or remove the AzureDatabricks outbound NSG rule - possible values are AllRules or NoAzureDatabricksRules."
         }
       }
     },
     "variables": {
       "managedResourceGroupName": "[concat('databricks-rg-', parameters('workspaceName'), '-', uniqueString(parameters('workspaceName'), resourceGroup().id))]",
       "managedResourceGroupId": "[subscriptionResourceId('Microsoft.Resources/resourceGroups', variables('managedResourceGroupName'))]"
     },
     "resources": [
       {
         "type": "Microsoft.Databricks/workspaces",
         "apiVersion": "[parameters('apiVersion')]",
         "name": "[parameters('workspaceName')]",
         "location": "[parameters('location')]",
         "sku": {
           "name": "[parameters('pricingTier')]"
         },
         "properties": {
           "ManagedResourceGroupId": "[variables('managedResourceGroupId')]",
           "publicNetworkAccess": "[parameters('publicNetworkAccess')]",
           "requiredNsgRules": "[parameters('requiredNsgRules')]",
           "parameters": {
             "enableNoPublicIp": {
               "value": "[parameters('enableNoPublicIp')]"
             }
           }
         }
       }
     ]
   }
   ```

   1. Go to the Azure portal [Custom deployment](https://portal.azure.com/#create/Microsoft.Template) page.
   2. Click **Build your own template in the editor**.
   3. Paste in the JSON for the template that you copied.
   4. Click **Save**.
   5. Fill in the parameters.
   6. To update an existing workspace, use the same parameters that you used to create the workspace, except for `enableNoPublicIp`, which you must set to `true`. Set the subscription, region, workspace name, subnet names, and resource ID of the existing VNet.

      Important

      The resource group name, workspace name, and subnet names are identical to your existing workspace so that this command updates the existing workspace rather than creating a new workspace.
   7. Click **Review + Create**.
   8. If there are no validation issues, click **Create**.

   The network update might take over 15 minutes to complete.

#### Apply an update using Terraform

For workspaces created with Terraform, you can update the workspace without recreating it.

Important

You must use `terraform-provider-azurerm` version 3.41.0 or later, so upgrade your Terraform provider version as needed. Earlier versions attempt to recreate the workspace if you change any of these settings.

Change the following workspace settings:

- `no_public_ip` in the `custom_parameters` block can be changed from `false` to `true`.

The network update might take over 15 minutes to complete.

### Validate the update

Once the workspace is in an active state, the update job is completed. Verify that the update was applied:

1. Open Azure Databricks in your web browser.
2. Start one of the workspace's clusters and wait until the cluster is fully started.
3. Go to your workspace instance in the Azure portal.
4. Click the blue ID next to the field label **Managed Resource Group**.
5. In that group, find the VMs for the cluster and click on one of them.
6. In the VM settings, within **Properties**, look for the fields in the **Networking** area.
7. Confirm that the Public IP address field is empty.

   If it's populated, the VM has a public IP address, which means the update failed.

### Temporary rollback of upgrading to secure cluster connectivity

If something goes wrong during deployment, you can temporarily reverse the process by setting `enableNoPublicIp` to `false`. However, disabling secure cluster connectivity is only supported as a temporary rollback before continuing the upgrade later. If this is necessary temporarily, you can follow the instructions above for upgrade but set `enableNoPublicIp` to `false` instead of true.
