---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/azure_managed_identities/05_Recommended_for_VNet_injected_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities in Unity Catalog to access storage - (Recommended for VNet-injected workspaces) Configure trusted access to Azure Storage based on your managed identity

[← Use a managed identity to access external storage managed in Unity Catalog](<04_Use_a_managed_identity_to_access_e.md>) · [Upgrade your existing Unity Catalog metastore to use a managed identity to access its root storage →](<06_Upgrade_your_existing_Unity_Catalo.md>) · section 5/6 of [Use Azure managed identities in Unity Catalog to access storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use Azure managed identities to connect to Azure Databricks Unity Catalog metastore root storage and other external storage accounts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your Azure Databricks workspace is deployed in your own Azure virtual network, also known as [“VNet injection”](<../../26_Security_compliance/vnet_inject/_index.md>), and you use a storage firewall to protect an Azure Data Lake Storage account, you must:

1. Enable your Azure Databricks workspace to access Azure Storage.
2. Enable your managed identity to access Azure Storage.

### Step 1. Enable your Azure Databricks workspace to access Azure Storage

You must configure network settings to allow your Azure Databricks workspace to access Azure Data Lake Storage. First, ensure that your Azure Databricks workspace is deployed in your own virtual network following [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../../26_Security_compliance/vnet_inject/_index.md>). You can then configure either [private endpoints](https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints) or [access from your virtual network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview) to allow connections from your subnets to your Azure Data Lake Storage account.

If you are using serverless compute like serverless SQL warehouses, you must grant access from the serverless compute plane to Azure Data Lake Storage. See [Serverless compute plane networking](<../../26_Security_compliance/serverless_network_security.md>).

### Step 2: Enable your managed identity to access Azure Storage

This step is necessary only if “Allow Azure services on the trusted services list to access this storage account” is disabled for your Azure Storage account. If that configuration is enabled:

- Any access connector for Azure Databricks in the same tenant as the storage account can access the storage account.
- Any Azure trusted service can access the storage account. See [Grant access to trusted Azure services](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security?tabs=azure-portal#grant-access-to-trusted-azure-services).

The instructions below include a step in which you disable this configuration. You can use the Azure Portal or the Azure CLI.

#### Use the Azure Portal

1. Log in to the Azure Portal, find and select the Azure Storage account, and go to the **Networking** tab.
2. Set **Public Network Access** to **Enabled from selected virtual networks and IP addresses**.

   As an option, you can instead set **Public Network Access** to **Disabled**. The managed identity can be used to bypass the check on public network access.
3. Under **Resource instances**, select a **Resource type** of **Microsoft.Databricks/accessConnectors** and select your Azure Databricks access connector.
4. Under **Exceptions**, clear the **Allow Azure services on the trusted services list to access this storage account** checkbox.

#### Use the Azure CLI

1. [Install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) and [sign in](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli). To sign in with a user account or service principal, see [Sign in with the Azure CLI](<../../23_Developers/azure_cli_login.md>).
2. Add a network rule to the storage account:

   ```
   az storage account network-rule add \
   -–subscription <subscription id of the resource group> \
   -–resource-id <resource Id of the access connector for Azure Databricks> \
   -–tenant-id <tenant Id> \
   -g <name of the Azure Storage resource group> \
   -–account-name <name of the Azure Storage resource> \
   ```

   Add the resource ID in the format:

   ```
   /subscriptions/12f34567-8ace-9c10-111c-aea8eba12345/resourceGroups/<resource-group>/providers/Microsoft.Databricks/accessConnectors/<connector-name>
   ```
3. After you create the network rule, go to your Azure Storage account in the Azure Portal and view the managed identity in the **Networking** tab under **Resource instances**, resource type `Microsoft.Databricks/accessConnectors`.
4. Under **Exceptions**, clear the **Allow Azure services on the trusted services list to access this storage account** checkbox.
5. Optionally, set **Public Network Access** to **Disabled**. The managed identity can be used to bypass the check on public network access.

   The standard approach is to keep this value set to **Enabled from selected virtual networks and IP addresses**.

## (Recommended) Configure Azure storage firewalls to allow access from serverless SQL warehouses

[Serverless SQL warehouses](<../../25_Administration/serverless.md>) are compute resources that run in the Azure subscription for Azure Databricks, not your Azure subscription. If you configure a firewall on Azure Data Lake Storage and you plan to use serverless SQL warehouses, you must configure the firewall to allow access from serverless SQL warehouses.

For instructions, see [Configure a firewall for serverless compute access](<../../26_Security_compliance/serverless_firewall_config/_index.md>).
