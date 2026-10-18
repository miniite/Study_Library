---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/customer_managed_keys_dbfs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Customer-managed keys for DBFS root

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use your own encryption key to encrypt the DBFS storage account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature is available only in the [Premium plan](https://databricks.com/product/pricing/platform-addons).

For additional control of your data, you can add your own key to protect and control access to some types of data. Azure Databricks has two customer-managed key features that involve different types of data and locations. For a comparison, see [Customer-managed keys for encryption](<customer_managed_keys.md>).

By default, the storage account is encrypted with Microsoft-managed keys. After you add a customer-managed key for DBFS root, Azure Databricks uses your key to encrypt all the data in the workspace's root Blob storage.

- The workspace storage account contains your workspace's [DBFS root](<../06_Data_guides/dbfs_root.md>), which is the default location in DBFS. [Databricks File System](<../06_Data_guides/dbfs.md>) (DBFS) is a distributed file system mounted into an Azure Databricks workspace and available on Azure Databricks clusters. DBFS is implemented as a Blob storage instance in your Azure Databricks workspace's managed resource group. The workspace storage account includes [MLflow Models](<../15_Machine_learning/models/_index.md>) and [Lakeflow pipelines](<../07_Data_Engineering/ldp.md>) data in your DBFS root (but not for [DBFS mounts](<../06_Data_guides/mounts.md>)).
- The workspace storage account also includes your workspace's system data (not directly accessible to you using DBFS paths), which includes job results, Databricks SQL results, notebook revisions, and some other workspace data.

Important

This feature affects your [DBFS root](<../06_Data_guides/dbfs_root.md>) but is not used for encrypting data on any [additional DBFS mounts](<../06_Data_guides/mounts.md>) such as DBFS mounts of additional Blob or ADLS storage. Mounts are a legacy access pattern. Databricks recommends using Unity Catalog for managing all data access. See [Connect to cloud object storage using Unity Catalog](<../06_Data_guides/cloud_storage/_index.md>).

You must use Azure Key Vault to store your customer-managed keys. You can store your keys in Azure Key Vault vaults or Azure Key Vault Managed Hardware Security Modules (HSMs). To learn more about Azure Key Vault vaults and HSMs, see [About Key Vault keys](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys). There are different instructions for using Azure Key Vault vaults and Azure Key Vault HSMs.

The Key Vault must be in the same Azure tenant as your Azure Databricks workspace.

You can enable customer-managed keys using Azure Key Vault vaults for your workspace storage account in three different ways:

- [Configure customer-managed keys for DBFS using the Azure portal](<cmk_dbfs_azure_portal.md>)
- [Configure customer-managed keys for DBFS using the Azure CLI](<cmk_dbfs_azure_cli.md>)
- [Configure customer-managed keys for DBFS using PowerShell](<cmk_dbfs_powershell.md>)

You can also enable customer-managed keys using Azure Key Vault HSMs for your workspace storage account in three different ways:

- [Configure HSM customer-managed keys for DBFS using the Azure portal](<cmk_hsm_dbfs_azure_portal.md>)
- [Configure HSM customer-managed keys for DBFS using the Azure CLI](<cmk_hsm_dbfs_azure_cli.md>)
- [Configure HSM customer-managed keys for DBFS using PowerShell](<cmk_hsm_dbfs_powershell.md>)
