---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/double_encryption"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/double-encryption"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure double encryption for DBFS root

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/double-encryption)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable double encryption for the storage (DBFS) root when you create a new Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/double-encryption](https://learn.microsoft.com/en-us/azure/databricks/security/keys/double-encryption); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature is available only in the [Premium plan](https://databricks.com/product/pricing/platform-addons).

[Databricks File System](<../06_Data_guides/dbfs.md>) (DBFS) is a distributed file system mounted into an Azure Databricks workspace and available on Azure Databricks clusters. DBFS is implemented as a storage account in your Azure Databricks workspace's managed resource group. The default location in DBFS is known as the [DBFS root](<../06_Data_guides/dbfs_root.md>).

Azure Storage automatically encrypts all data in the workspace storage account, including DBFS root storage, at the service level using 256-bit AES encryption. This is one of the strongest block ciphers available and is FIPS 140-2 compliant. If you require higher levels of assurance that your data is secure, you can also enable 256-bit AES encryption at the Azure Storage infrastructure level. When infrastructure encryption is enabled, data in a storage account is encrypted twice, once at the service level and once at the infrastructure level, with two different encryption algorithms and two different keys. [Double encryption](https://learn.microsoft.com/en-us/azure/security/fundamentals/double-encryption) of Azure Storage data protects against a scenario where one of the encryption algorithms or keys is compromised. In this scenario, the additional layer of encryption continues to protect your data.

This article describes how to create a workspace that adds infrastructure encryption (and therefore double encryption) for a workspace storage account. You must enable infrastructure encryption at workspace creation; you cannot add infrastructure encryption to an existing workspace.

## Requirements

- [Premium plan](https://databricks.com/product/pricing/platform-addons)

## Create a workspace with double encryption using the Azure portal

Follow the instructions for creating a workspace using the Azure portal in [Quickstart: Run a Spark job on Azure Databricks Workspace using the Azure portal](https://learn.microsoft.com/en-us/azure/databricks/scenarios/quickstart-create-databricks-workspace-portal), adding these steps:

1. In PowerShell, run the following commands, which will allow you to enable infrastructure encryption in the Azure portal.

   ```powershell
   Register-AzProviderFeature -ProviderNamespace Microsoft.Storage -FeatureName AllowRequireInfraStructureEncryption

   Get-AzProviderFeature -ProviderNamespace Microsoft.Storage -FeatureName AllowRequireInfraStructureEncryption
   ```
2. On the **Create an Azure Databricks workspace** page (**Create a resource > Analytics > Azure Databricks**), click the **Advanced** tab.
3. Next to **Enable Infrastructure Encryption**, select **Yes**.

   ![Enable double encryption at workspace creation](<../_media/enable_double_encryption_be6cf1_ed60c8.png>)
4. When you have finished your workspace configuration and created the workspace, verify that infrastructure encryption is enabled.

   In the resource page for the Azure Databricks workspace, go to the sidebar menu and select **Settings > Encryption**. Confirm that **Enable Infrastructure Encryption** is selected.

   ![Verify double encryption after workspace creation](<../_media/double_encryption_enabled_0e2d26_9ebfb5.png>)

## Create a workspace with double encryption using PowerShell

Follow the instructions in [Deploy a workspace with PowerShell](<../25_Administration/powershell.md>), adding the option `-RequireInfrastructureEncryption` to the command you run in the **Create an Azure Databricks workspace** step:

For example,

```powershell
New-AzDatabricksWorkspace -Name databricks-test -ResourceGroupName testgroup -Location eastus -ManagedResourceGroupName databricks-group -Sku premium -RequireInfrastructureEncryption
```

After your workspace is created, verify that infrastructure encryption is enabled by running:

```powershell
Get-AzDatabricksWorkspace  -Name <workspace-name> -ResourceGroupName <resource-group> | fl
```

`RequireInfrastructureEncryption` should be set to `true`.

For more information about PowerShell cmdlets for Azure Databricks workspaces, see the [Az.Databricks module reference](https://learn.microsoft.com/en-us/powershell/module/az.databricks/?view=azps-5.7.0).

## Create a workspace with double encryption using the Azure CLI

When you create a workspace using the Azure CLI, include the option `--require-infrastructure-encryption`.

For example,

```bash
az databricks workspace create --name <workspace-name> --location <workspace-location> --resource-group <resource-group> --sku premium --require-infrastructure-encryption
```

After your workspace is created, verify that infrastructure encryption is enabled by running:

```bash
az databricks workspace show --name <workspace-name> --resource-group <resource-group>
```

The `requireInfrastructureEncryption` field should be present in the encryption property and set to `true`.

For more information about Azure CLI commands for Azure Databricks workspaces, see the [az databricks workspace command reference](https://learn.microsoft.com/en-us/cli/azure/ext/databricks/databricks/workspace).
