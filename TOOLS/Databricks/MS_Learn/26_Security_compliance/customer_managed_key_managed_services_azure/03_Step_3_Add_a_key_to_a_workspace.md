---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/customer_managed_key_managed_services_azure/03_Step_3_Add_a_key_to_a_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable customer-managed keys for managed services - Step 3: Add a key to a workspace

[← Step 2: Prepare a key](<02_Step_2_Prepare_a_key.md>) · [Step 4 (optional): Re-import notebooks →](<04_Step_4_optional_Re_import_notebook.md>) · section 3/6 of [Enable customer-managed keys for managed services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to configure your own keys (customer-managed keys) for Azure Databricks managed services data in the control plane (notebooks, secrets, Databricks SQL queries, and Databricks SQL query history).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can deploy a new workspace with a customer-managed key for managed services or add a key to an existing workspace. You can do both with Azure CLI, Powershell, ARM templates, Azure portal, or other tools. This section includes details for multiple deployment options:

- [Use the Azure portal with no template](#deploy-ui)
- [Use the Azure CLI with no template](#deploy-cli-no-template)
- [Use Powershell with no template](#deploy-powershell-no-template)
- [Apply changes with an ARM template](#deploy-template)

### Use the Azure portal with no template

1. Go to the [Azure Portal homepage](https://portal.azure.com/).
2. Click **Create a resource** in the top left corner of the page.
3. Within the search bar, type `Azure Databricks` and click the **Azure Databricks** option.
4. Click **Create** in the Azure Databricks widget.
5. Enter values for the input fields on the **Basics** and **Networking** tabs.
6. After you reach the **Encryption** tab:

   - For creating a workspace, enable **Use your own key** in the Managed Services section.
   - For updating a workspace, enable **Managed Services**.
7. Set the encryption fields.

   ![Show fields in the Managed Disks section of the Azure Databricks blade](<../../_media/azure_cmk_managed_services_access_ui_b23_1637b3.png>)

   - In the **Key Identifier** field, paste the Key Identifier of your Azure Key Vault key.
   - In the **Subscription** dropdown, enter the subscription name of your Azure Key Vault key.
8. Complete the remaining tabs and click **Review + Create** (for new workspace) or **Save** (for updating a workspace).

Important

If you rotate the key, you must keep the old key available for 24 hours.

### Use the Azure CLI with no template

1. Grant the Key Vault Crypto Service Encryption User role to Azure Databricks and your Azure Databricks storage account managed identity on your key vault:

   ```bash
   az keyvault role assignment create \
                           --role "Key Vault Crypto Service Encryption User"  \
                          --assignee-object-id <azure-databricks-service-object-id>

   az keyvault role assignment create \
                           --role "Key Vault Crypto Service Encryption User"  \
                          --assignee <storage-account-managed-identity>
   ```

Note

If your key vault is using access policies instead of RBAC, follow these instructions:

Replace `<key-vault-name>` with the vault name that you used in the previous step and replace `<object-id>` with the object ID of the `AzureDatabricks` application.

```bash
az keyvault set-policy -n <key-vault-name> \
                       --key-permissions get wrapKey unwrapKey  \
                       --object-id <object-id>
```

1. Create or update a workspace:

   For both creation and update, add these fields to the command:

   - `managed-services-key-name`: Key name
   - `managed-services-key-vault`: Key vault URI
   - `managed-services-key-version`: Key version. Use the specific key version and not `latest`.

   Example creation of a workspace using these fields:

   ```bash
   az databricks workspace create --name <workspace-name> \
   --resource-group <resource-group-name> \
   --location <location> \
   --sku premium \
   --managed-services-key-name <key-name> \
   --managed-services-key-vault <key-vault-uri> \
   --managed-services-key-version <key-version>
   ```

   Example update of a workspace using these fields:

   ```bash
   az databricks workspace update --name <workspace-name> \
   --resource-group <resource-group-name> \
   --managed-services-key-name <key-name> \
   --managed-services-key-vault <key-vault-uri> \
   --managed-services-key-version <key-version>
   ```

Important

If you rotate the key, you must keep the old key available for 24 hours.

### Use Powershell with no template

To create or update a workspace, add the following parameters to the command for your new key:

- `ManagedServicesKeyVaultPropertiesKeyName`: Key name
- `ManagedServicesKeyVaultPropertiesKeyVaultUri`: Key URI
- `ManagedServicesKeyVaultPropertiesKeyVersion`: Key version. Use the specific key version and not `latest`.

Example workspace creation with these fields:

```powershell
New-AzDatabricksWorkspace -Name <workspace-name> \
-ResourceGroupName <resource-group-name> \
-location $keyVault.Location \
-sku premium \
-ManagedServicesKeyVaultPropertiesKeyName $key.Name \
-ManagedServicesKeyVaultPropertiesKeyVaultUri $keyVault.VaultUri \
-ManagedServicesKeyVaultPropertiesKeyVersion $key.Version
```

Example workspace update with these fields:

```powershell
Update-AzDatabricksWorkspace -Name <workspace-name> \
-ResourceGroupName <resource-group-name> \
-sku premium \
-ManagedServicesKeyVaultPropertiesKeyName $key.Name \
-ManagedServicesKeyVaultPropertiesKeyVaultUri $keyVault.VaultUri \
-ManagedServicesKeyVaultPropertiesKeyVersion $key.Version
```

Important

If you rotate the key, you must keep the old key available for 24 hours.

### Apply changes with an ARM template

The following ARM template creates a new workspace with a customer-managed key, using the API version `2023-02-01` for resource `Microsoft.Databricks/workspaces`. Save this text locally to a file named `databricks-cmk-template.json`.

This example template does not include all possible Azure Databricks features, such as providing your own [VNet](<../vnet_inject/_index.md>) in which to deploy the workspace.

Important

If you already use a template, merge this template's extra parameters, resources, and outputs into your existing template.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "workspaceName": {
      "type": "string",
      "metadata": {
        "description": "The name of the Azure Databricks workspace to create."
      }
    },
    "pricingTier": {
      "type": "string",
      "defaultValue": "premium",
      "allowedValues": ["standard", "premium"],
      "metadata": {
        "description": "The pricing tier of workspace."
      }
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]",
      "metadata": {
        "description": "Location for all resources."
      }
    },
    "apiVersion": {
      "type": "string",
      "defaultValue": "2023-02-01",
      "allowedValues": ["2023-02-01", "2021-04-01-preview"],
      "metadata": {
        "description": "The api version to create the workspace resources"
      }
    },
    "keyvaultUri": {
      "type": "string",
      "metadata": {
        "description": "The Key Vault URI for customer-managed key for managed services"
      }
    },
    "keyName": {
      "type": "string",
      "metadata": {
        "description": "The key name used for customer-managed key for managed services"
      }
    },
    "keyVersion": {
      "type": "string",
      "metadata": {
        "description": "The key version used for customer-managed key for managed services. Use the specific key version and not `latest`."
      }
    }
  },
  "variables": {
    "managedResourceGroupName": "[concat('databricks-rg-', parameters('workspaceName'), '-', uniqueString(parameters('workspaceName'), resourceGroup().id))]"
  },
  "resources": [
    {
      "type": "Microsoft.Databricks/workspaces",
      "name": "[parameters('workspaceName')]",
      "location": "[parameters('location')]",
      "apiVersion": "[parameters('apiVersion')]",
      "sku": {
        "name": "[parameters('pricingTier')]"
      },
      "properties": {
        "ManagedResourceGroupId": "[concat(subscription().id, '/resourceGroups/', variables('managedResourceGroupName'))]",
        "encryption": {
          "entities": {
            "managedServices": {
              "keySource": "Microsoft.Keyvault",
              "keyVaultProperties": {
                "keyVaultUri": "[parameters('keyvaultUri')]",
                "keyName": "[parameters('keyName')]",
                "keyVersion": "[parameters('keyVersion')]"
              }
            }
          }
        }
      }
    }
  ],
  "outputs": {
    "workspace": {
      "type": "object",
      "value": "[reference(resourceId('Microsoft.Databricks/workspaces', parameters('workspaceName')))]"
    }
  }
}
```

If you use another template already, you can merge this template's parameters, resources, and outputs into your existing template.

To use this template to create or update a workspace, choose one of these deployment options:

- [Apply a template with the Azure CLI](#create-workspace-template-cli)
- [Apply a template with the Azure portal](#create-workspace-template-portal)

### Apply a template with the Azure CLI

To create a new workspace with Azure CLI, run the following command:

```bash
az deployment group create --resource-group <resource-group-name>  \
                           --template-file <file-name>.json \
                           --parameters workspaceName=<new-workspace-name> \
                           keyvaultUri=<keyvaultUrl> \
                           keyName=<keyName> keyVersion=<keyVersion>
```

Note

Use the specific key version and not `latest`.

To update an existing workspace to use a customer-managed key workspace (or to rotate the existing key) using Azure CLI:

1. If your ARM template that deployed the workspace never added customer-managed keys, add the `resources.properties.encryption` section and its related parameters. See the template earlier in this article.

   1. Add the `resources.properties.encryption` section from the template.
   2. In the `parameters` section, add three new parameters `keyvaultUri`, `keyName`, and `keyVersion` from the template.
   3. In the `parameters` section, remove `"type": "string",` from the template.
2. Run the same command as for creating a new workspace. As long as the resource group name and the workspace name are identical to your existing workspace, this command updates the existing workspace rather than creating a new workspace.

   ```bash
   az deployment group create --resource-group <existing-resource-group-name>  \
                              --template-file <file-name>.json \
                              --parameters workspaceName=<existing-workspace-name> \
                              keyvaultUri=<keyvaultUrl> \
                              keyName=<keyName> keyVersion=<keyVersion>
   ```

   Other than changes in the key-related parameters, use the same parameters that were used for creating the workspace.

   Important

   If you rotate the key, you must keep the old key available for 24 hours.

### Apply a template with the Azure portal

To use the template in the Azure portal to create or update a workspace:

1. Go to the [Custom deployment](https://portal.azure.com/#create/Microsoft.Template) page.
2. Click **Build your own template in the editor**.
3. Paste in the JSON.
4. Click **Save**.
5. Fill in the parameters.

   To update an existing workspace, use the same parameters that you used to create the workspace. To add a key for the first time, add the three key-related parameters. To rotate the key, change some or all of the key-related parameters. Ensure the resource group name and the workspace name are identical to your existing workspace. If they are the same, this command updates the existing workspace rather than creating a new workspace.

   Other than changes in the key-related parameters, use the same parameters that were used for creating the workspace.
6. Click **Review + Create**.
7. If there are no validation issues, click **Create**.

   Important

   If you rotate the key, you must keep the old key available for 24 hours.

For more details, see the Azure article [Quickstart: Create and deploy ARM templates by using the Azure portal](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/quickstart-create-templates-use-the-portal).
