---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_services_azure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Customer-managed keys for managed services

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure your own HSM and software keys (customer-managed keys) for Azure Databricks managed services data in the control plane (notebooks, secrets, Databricks SQL queries, and Databricks SQL query history).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).

For additional control of your data, you can add your own key to protect and control access to some types of data. Azure Databricks has three customer-managed key features for different types of data and locations. To compare them, see [Customer-managed keys for encryption](<customer_managed_keys.md>).

Managed services data in the Azure Databricks [control plane](<../17_Architecture/high_level_architecture.md>) is encrypted at rest. You can add a customer-managed key for managed services to help protect and control access to the following types of encrypted data:

- Notebook source in the Azure Databricks control plane
- Notebook results for notebooks run interactively (not as jobs) that are stored in the control plane. By default, larger results are also stored in your workspace root bucket. You can configure Azure Databricks to [store all interactive notebook results in your cloud account](<../25_Administration/storage.md>).
- Secrets stored by the [secret manager APIs](<secrets/_index.md>).
- [AI/BI dashboards](<../16_Business_intelligence/dashboards.md>).
- [Genie Agents](<../11_Genie/genie_agents.md>).
- Databricks SQL [queries and query history](<sql_encryption.md>).
- Personal access tokens (PAT) or other credentials used to [set up Git integration with Databricks Git folders](<../23_Developers/repos_setup/_index.md>).

After you add a customer-managed key for managed services encryption for a workspace, Azure Databricks uses your key to control access to the key that encrypts future write operations to your workspace's managed services data. Existing data is not re-encrypted. The data encryption key is cached in memory for several read and write operations and evicted from memory at a regular interval. New requests for that data require another request to your cloud service's key management system. If you delete or revoke your key, reading or writing to the protected data fails at the end of the cache time interval. You can rotate (update) the customer-managed key at a later time.

Important

If you rotate the key, you must keep the old key available for 24 hours.

This feature does not encrypt data stored outside the [control plane](<../17_Architecture/high_level_architecture.md>). To encrypt data in your workspace storage account, refer to [Customer-managed keys for DBFS root](<customer_managed_keys_dbfs.md>).

You can enable customer-managed keys using Azure Key Vault vaults or Azure Key Vault HSMs:

- [Enable customer-managed keys for managed services](<customer_managed_key_managed_services_azure/_index.md>)
- [Enable HSM customer-managed keys for managed services](<cmk_hsm_managed_services_azure.md>)

## Reading encrypted system table fields

If you have configured customer-managed keys (CMK) for managed services in your workspace, [query history system table](<../25_Administration/query_history/_index.md>) fields `statement_text` and `error_message` are by default encrypted. Account admins can update the `system` catalog's data encryption settings to decrypt these fields. For more information, see [Reading encrypted fields](<../25_Administration/query_history/_index.md>).
