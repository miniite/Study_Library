---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/customer_managed_key_managed_services_azure/01_Requirements_Step_1_Set_up_a_key_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable customer-managed keys for managed services - Requirements + Step 1: Set up a key vault

[← overview](<_index.md>) · [Step 2: Prepare a key →](<02_Step_2_Prepare_a_key.md>) · section 1/6 of [Enable customer-managed keys for managed services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to configure your own keys (customer-managed keys) for Azure Databricks managed services data in the control plane (notebooks, secrets, Databricks SQL queries, and Databricks SQL query history).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- To use the Azure CLI for these tasks, [install the Azure CLI tool](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli#install) and install the Databricks extension:

  ```bash
  az extension add --name databricks
  ```
- To use Powershell for these tasks, [install Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/install-az-ps) and install [the Databricks Powershell module](https://www.powershellgallery.com/packages/Az.Databricks). You must also log in:

  ```powershell
  Connect-AzAccount
  ```

  To log in to your Azure account with a user account or service principal, see [Authenticate with Azure PowerShell](<../../23_Developers/azure_powershell_login.md>).

You must create an Azure Key Vault instance and set its permissions. You can do this through the Azure portal, CLI, or APIs.

Important

The key vault must be in the same Azure tenant as your Azure Databricks workspace.

These instructions offer details multiple deployment options:

- [Use the Azure portal](#vault-ui)
- [Use the Azure CLI](#vault-cli)
- [Use Azure Powershell](#vault-powershell)

### Use the Azure portal

1. Create or select a key vault:

   - To create a key vault, go to the [Azure portal page for creating a key vault](https://portal.azure.com/#create/Microsoft.KeyVault). Click **+ Create**. Enter the resource group name, key vault name, region, and pricing tier. Click **Review + create** and then click **Create**.
   - To use an existing key vault, copy its key vault name for the next step.
2. Get the object ID of the **AzureDatabricks** application:

   1. In the Azure portal, go to Microsoft Entra ID.
   2. Select **Enterprise Applications** from the sidebar menu.
   3. Search for `AzureDatabricks` and click the Enterprise Application in the results.
   4. From **Properties**, copy the object ID.
3. Grant permissions to key vault using Azure RBAC:
4. Navigate to the Azure Key Vault instance that you will use to configure customer managed keys for managed services for your workspace.
5. In the sidebar, click **Access control (IAM)**.
6. Click **+ Add > Add role assignment**.
7. On the **Role** tab, select `Key Vault Crypto Service Encryption User`.
8. On the **Members** tab, click **+ Select members**.
9. Search for and select `AzureDatabricks` using the object ID you copied in the previous step.
10. In **Select members**, also search for and select the Azure Databricks storage account managed identity.
11. Click **Review + assign > Review + assign**.

Note

If your key vault is using access policies instead of RBAC, follow these instructions:

1. Add an access policy to key vault using the Azure portal:
   1. Navigate to the Azure Key Vault instances that you will use to configure customer managed keys for managed services for your workspace.
   2. Click the **Access policies** tab from the left-side panel.
   3. Select the **Create button** found at the top of the page.
   4. Under the **Key permissions** section in the **Permissions** tab, enable **Get**, **Unwrap Key**, and **Wrap key**.
   5. Click **Next**.
   6. On the **Principal** tab, type `AzureDatabricks` and scroll to the first Enterprise Application result that has an Application ID of `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d` and select it.
   7. Continue to the **Review + create** tab and click b.

### Use the Azure CLI

Use the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to complete the following instructions.

1. Create a key vault or select an existing key vault:

   - To create a key vault, use the following Azure CLI command and replace the items in brackets with your region, key vault name, resource group name, and location:

     ```bash
     az keyvault create --location <region> \
                        --name <key-vault-name> \
                        --resource-group <resource-group-name> \
                        --location <location> \
                        --enable-purge-protection
     ```
   - To use an existing key vault, copy the key vault name for the next step.
2. Get the object ID of the **AzureDatabricks** application with the Azure CLI.

   ```bash
   az ad sp show --id "2ff814a6-3304-4ab8-85cb-cd0e6f879c1d" \
                 --query "id" \
                 --output tsv
   ```
3. Confirm that you are using the correct Azure subscription:

   ```bash
   az account set --subscription {subscription_id}
   ```

### Use Azure Powershell

You can create a new key vault or use an existing one.

Create a key vault:

```powershell
$keyVault = New-AzKeyVault -Name <key-vault-name> \
-ResourceGroupName <resource-group-name> \
-Location <location> \
-sku <sku> \
-EnablePurgeProtection
```

Use an existing key vault:

```powershell
$keyVault = Get-AzKeyVault -VaultName <key-vault-name>
```
