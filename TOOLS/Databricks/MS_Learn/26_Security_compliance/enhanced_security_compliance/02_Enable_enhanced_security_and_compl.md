---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/enhanced_security_compliance/02_Enable_enhanced_security_and_compl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure enhanced security and compliance settings - Enable enhanced security and compliance features on a workspace

[← Requirements](<01_Requirements.md>) · [Confirm that the compliance security profile is enabled for a workspace →](<03_Confirm_that_the_compliance_securi.md>) · section 2/3 of [Configure enhanced security and compliance settings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about the Enhanced Security and Compliance add-on.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a workspace with enhanced security and compliance features using the Azure portal, the Azure CLI, Powershell, an ARM template, or Terraform.

### Use the Azure portal

1. In the Azure portal, click the **Settings > Security & compliance** an existing Azure Databricks workspace or on the Azure Databricks workspace creation page.
2. To enable the compliance security profile, select the checkbox next to **Enable compliance security profile**. In the dropdown, select one or more compliance standards or select **None**. The dropdown lists compliance standards available in your workspace region.

   

   If you enable the compliance security profile or add compliance standards, those selections are permanent for that workspace.
3. To enable enhanced security monitoring, select the checkbox **Enable enhanced security monitoring**.
4. To enable automatic cluster update, select the checkbox **Enable automatic cluster update**.

   To configure the maintenance window and its frequency, see [Automatic cluster update](<../../25_Administration/automatic_cluster_update.md>)

### Use the Azure CLI

You can create a workspace with enhanced security and compliance features using the Azure CLI. Possible compliance standards include: `HIPAA`, `PCI_DSS`, `HITRUST`, `IRAP_PROTECTED`, `UK_CYBER_ESSENTIALS_PLUS`, `CANADA_PROTECTED_B`, or `NONE`. You can select more than one compliance standard. For example:

```bash
az databricks workspace create --resource-group MyResourceGroup --name MyWorkspace --location westus --sku premium --enable-compliance-security-profile --compliance-standards='["HIPAA"]' --enable-automatic-cluster-update --enable-enhanced-security-monitoring
```

### Use Powershell

You can create a workspace with enhanced security and compliance features using Powershell. Possible compliance standards include: `HIPAA`, `PCI_DSS`, `HITRUST`, `IRAP_PROTECTED`, `UK_CYBER_ESSENTIALS_PLUS`, `CANADA_PROTECTED_B`, or `NONE`. You can select more than one compliance standard. For example:

```powershell
New-AzDatabricksWorkspace -Name MyWorkspace -ResourceGroupName MyResourceGroup -Location westus -Sku "Premium" -EnhancedSecurityMonitoring 'Enabled' -AutomaticClusterUpdate 'Enabled' -EnhancedSecurityCompliance 'Enabled' -ComplianceStandard @("HIPAA","PCI_DSS")
```

### Use an ARM template

You can configure the Enhanced Security and Compliance add-on features with an ARM template that Databricks provides. It contains additional parameters that you can set to `Enabled` or `Disabled`. If you want to add them to an existing template to update the workspace, you can do so. You can set features independently except as indicated:

- `complianceSecurityProfile`: Enables the compliance security profile. Once enabled, this feature is permanently enabled on the workspace.
- `complianceStandards`: Configures an array of compliance standards to use with the compliance security profile.
  - If `complianceSecurityProfile` is set to `Disabled`, pass an empty array.
  - If `complianceSecurityProfile` is set to `Enabled`, you must pass an array of one or more strings that specify which (if any) compliance standards you want for your workspace. Possible selections are `HIPAA`, `PCI_DSS`, `HITRUST`, `IRAP_PROTECTED`, `UK_CYBER_ESSENTIALS_PLUS`, `CANADA_PROTECTED_B`, or `NONE`. Add the single array element `NONE` if you are using the compliance security profile only for its security benefits but not to process any regulated data.
- `enhancedSecurityMonitoring` — Enables enhanced security monitoring. If the compliance security profile is enabled, you must set this feature to `Enabled` explicitly in the template.
- `automaticClusterUpdate` — Enables automatic cluster update. If the compliance security profile is enabled, you must set this feature to `Enabled` explicitly in the template. To configure the maintenance window and its frequency, see [Automatic cluster update](<../../25_Administration/automatic_cluster_update.md>).

To update a workspace with one or more of these features, follow the same instructions for deploying a custom template as you would for creating a new workspace with a template. However, check that you use your original template and then copy the fields from the provided example template into your existing workspace template.

#### Workspace template with enhanced security and compliance features

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "disablePublicIp": {
      "type": "bool",
      "defaultValue": false,
      "metadata": {
        "description": "Specifies whether to deploy Azure Databricks workspace with secure cluster connectivity (No Public IP) enabled."
      }
    },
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
    "automaticClusterUpdate": {
      "type": "string",
      "defaultValue": "Disabled",
      "allowedValues": ["Disabled", "Enabled"],
      "metadata": {
        "description": "Enable/Disable automatic cluster update"
      }
    },
    "enhancedSecurityMonitoring": {
      "type": "string",
      "defaultValue": "Disabled",
      "allowedValues": ["Disabled", "Enabled"],
      "metadata": {
        "description": "Enable/Disable enhanced security monitoring"
      }
    },
    "complianceSecurityProfile": {
      "type": "string",
      "defaultValue": "Disabled",
      "allowedValues": ["Disabled", "Enabled"],
      "metadata": {
        "description": "Enable/Disable the Compliance Security Profile"
      }
    },
    "complianceStandards": {
      "type": "array",
      "defaultValue": [],
      "allowedValues": [
        [],
        ["NONE"],
        ["HIPAA"],
        ["PCI_DSS"],
        ["HITRUST"],
        ["IRAP_PROTECTED"],
        ["UK_CYBER_ESSENTIALS_PLUS"],
        ["CANADA_PROTECTED_B"]
      ],
      "metadata": {
        "description": "Specify the desired compliance standards for your compliance security profile"
      }
    }
  },
  "variables": {
    "managedResourceGroupName": "[format('databricks-rg-{0}-{1}', parameters('workspaceName'), uniqueString(parameters('workspaceName'), resourceGroup().id))]",
    "trimmedMRGName": "[substring(variables('managedResourceGroupName'), 0, min(length(variables('managedResourceGroupName')), 90))]",
    "managedResourceGroupId": "[format('{0}/resourceGroups/{1}', subscription().id, variables('trimmedMRGName'))]"
  },
  "resources": [
    {
      "type": "Microsoft.Databricks/workspaces",
      "apiVersion": "2023-09-15-preview",
      "name": "[parameters('workspaceName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "[parameters('pricingTier')]"
      },
      "properties": {
        "managedResourceGroupId": "[variables('managedResourceGroupId')]",
        "parameters": {
          "enableNoPublicIp": {
            "value": "[parameters('disablePublicIp')]"
          }
        },
        "enhancedSecurityCompliance": {
          "automaticClusterUpdate": {
            "value": "[parameters('automaticClusterUpdate')]"
          },
          "complianceSecurityProfile": {
            "value": "[parameters('complianceSecurityProfile')]",
            "complianceStandards": "[parameters('complianceStandards')]"
          },
          "enhancedSecurityMonitoring": {
            "value": "[parameters('enhancedSecurityMonitoring')]"
          }
        }
      }
    }
  ],
  "outputs": {
    "workspace": {
      "type": "object",
      "value": "[reference(resourceId('Microsoft.Databricks/workspaces', parameters('workspaceName')), '2023-09-15-preview', 'full')]"
    }
  }
}
```

### Use Terraform

Enhanced security and compliance can also be enabled on a Azure Databricks workspace using the `azurerm` Terraform plugin for Databricks. When using Terraform, only `HIPAA`, `PCI_DSS`, or `NONE` can be added as compliance standards. Other compliance standards must be configured through the Azure portal, Azure CLI, PowerShell, or ARM templates.

For more information about the `azurerm` Terraform plugin, see [azurerm\_databricks\_workspace](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/databricks_workspace).

For example, to create an Azure Databricks workspace with compliance controls enabled, use the following:

```
resource "azurerm_databricks_workspace" "this" {
  name                        = "${local.prefix}-workspace"
  resource_group_name         = azurerm_resource_group.this.name
  location                    = azurerm_resource_group.this.location
  sku                         = "premium"
  managed_resource_group_name = "${local.prefix}-workspace-rg"
  tags                        = local.tags

  enhanced_security_compliance {
  automatic_cluster_update_enabled    = true
  compliance_security_profile_enabled   = true
  compliance_security_profile_standards = ["HIPAA", "PCI_DSS", "NONE"]
  enhanced_security_monitoring_enabled  = true
  }
}
```
