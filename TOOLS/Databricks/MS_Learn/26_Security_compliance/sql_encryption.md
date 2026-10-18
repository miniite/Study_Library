---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/sql_encryption"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/sql-encryption"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Encrypt queries, query history, and query results

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/sql-encryption)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage Databricks SQL encryption. Understand how to encrypt queries, query history, and results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/sql-encryption](https://learn.microsoft.com/en-us/azure/databricks/security/keys/sql-encryption); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature is available with the [Premium plan](https://databricks.com/product/pricing/platform-addons).

You can encrypt the data at rest for queries and query history. The details vary by the type of object.

## Use your key to encrypt queries and query history

You can use your own key from Azure Key Vault to encrypt the Databricks SQL queries and your query history stored in the Azure Databricks [control plane](<../17_Architecture/high_level_architecture.md>).

If you've already configured your own key for a workspace to encrypt data for managed services, then no further action is required. The same customer-managed key for managed services also encrypts the Databricks SQL queries and query history. This key encrypts data stored at rest. It does not affect data in transit or in memory. To learn about this feature and to configure encryption, see [Customer-managed keys for managed services](<cmk_managed_services_azure.md>).

Databricks SQL queries and query history that were stored before you added the key or before May 20, 2021 are not guaranteed to use this key to help protect and control access to the data.

## Use your key to encrypt query results

You can use your own key from Azure Key Vault to encrypt your Databricks SQL query results, which are stored in your workspace storage account that Azure Databricks created during workspace setup. This key encrypts data stored at rest. It does not affect data in transit or in memory. See [customer-managed keys for workspace DBFS root storage](<customer_managed_keys_dbfs.md>).
