---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/customer_managed_key_managed_services_azure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable customer-managed keys for managed services

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure your own keys (customer-managed keys) for Azure Databricks managed services data in the control plane (notebooks, secrets, Databricks SQL queries, and Databricks SQL query history).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).

For additional control of your data, you can add your own key to protect and control access to some types of data. Azure Databricks has multiple customer-managed key features. To compare the related features, see [Customer-managed keys for encryption](<../customer_managed_keys.md>).

Tip

This article describes how to configure your own key from Azure Key Vault vaults for managed services. For instructions on using a key from Azure Key Vault Managed HSM, see [Enable HSM customer-managed keys for managed services](<../cmk_hsm_managed_services_azure.md>).

Managed services data in the Azure Databricks [control plane](<../../17_Architecture/high_level_architecture.md>) is encrypted at rest. You can add a customer-managed key for managed services to help protect and control access to the following types of encrypted data:

- Notebook source in the Azure Databricks [control plane](<../../17_Architecture/high_level_architecture.md>).
- Notebook results for notebooks run interactively (not as jobs) that are stored in the control plane. By default, larger results are also stored in your workspace root bucket. You can configure Azure Databricks to [store all interactive notebook results in your cloud account](<../../25_Administration/storage.md>).
- Secrets stored by the [secret manager APIs](<../secrets/_index.md>).
- Databricks SQL [queries and query history](<../sql_encryption.md>).
- Personal access tokens (PAT) or other credentials used to [set up Git integration with Databricks Git folders](<../../23_Developers/repos_setup/_index.md>).

After you add a customer-managed key encryption for a workspace, Azure Databricks uses your key to control access to the key that encrypts future write operations to your workspace's managed services data. Existing data is not re-encrypted. The data encryption key is cached in memory for several read and write operations and evicted from memory at a regular interval. New requests for that data require another request to your cloud service's key management system. If you delete or revoke your key, reading or writing to the protected data fails at the end of the cache time interval.

You can rotate (update) the customer-managed key at a later time. See [Rotate the key at a later time](#rotate).

This feature does not encrypt data stored outside of the [control plane](<../../17_Architecture/high_level_architecture.md>). For other customer-managed key features, see [Customer-managed keys for encryption](<../customer_managed_keys.md>)

Important

After you enable customer-managed keys for managed services for a workspace, you cannot disable it.

## Sections (read in order)

1. [Requirements + Step 1: Set up a key vault](<01_Requirements_Step_1_Set_up_a_key_v.md>)
2. [Step 2: Prepare a key](<02_Step_2_Prepare_a_key.md>)
3. [Step 3: Add a key to a workspace](<03_Step_3_Add_a_key_to_a_workspace.md>)
4. [Step 4 (optional): Re-import notebooks](<04_Step_4_optional_Re_import_notebook.md>)
5. [Rotate the key at a later time](<05_Rotate_the_key_at_a_later_time.md>)
6. [Troubleshooting](<06_Troubleshooting.md>)
