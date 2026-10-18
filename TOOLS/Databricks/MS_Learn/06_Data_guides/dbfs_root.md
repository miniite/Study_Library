---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/dbfs_root"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dbfs/dbfs-root"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recommendations for working with DBFS root

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dbfs/dbfs-root)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn Databricks recommendations for storing data on the DBFS root.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dbfs/dbfs-root](https://learn.microsoft.com/en-us/azure/databricks/dbfs/dbfs-root); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Both DBFS root and DBFS mounts are deprecated and not recommended by Databricks. New accounts are provisioned without access to these features. Databricks recommends using Unity Catalog [volumes](<volumes/_index.md>), [external locations](<cloud_storage/_index.md>), or [workspace files](<files_9adc0c/_index.md>) instead.

Azure Databricks uses the DBFS root directory as a [default location](<root_locations.md>) for some workspace actions. Databricks recommends against storing any production data or sensitive information in the DBFS root. This article focuses on recommendations to avoid accidental exposure of sensitive data on the DBFS root.

Note

Azure Databricks configures a separate private storage location for persisting data and configurations in customer-owned cloud storage, known as the internal DBFS. This location is not exposed to users.

Important

Starting on March 6, 2023, new Azure Databricks workspaces use Azure Data Lake Storage storage accounts for the DBFS root. Previously provisioned workspaces use Blob Storage.

## Educate users not to store data on DBFS root

Because the DBFS root is accessible to all users in a workspace, all users can access any data stored here. It is important to instruct users to avoid using this location for storing sensitive data. The default location for managed tables in the Hive metastore on Azure Databricks is the DBFS root; to prevent end users who create managed tables from writing to the DBFS root, declare a location on external storage when creating databases in the Hive metastore.

Unity Catalog managed tables use a secure storage location by default. Databricks recommends using Unity Catalog for managed tables.

## Use audit logging to monitor activity

Note

For details about DBFS audit events, see [DBFS events](<../25_Administration/audit_logs_05dc40/_index.md>).

## Encrypt DBFS root data with a customer-managed key

You can encrypt DBFS root data with a customer-managed key. See [Customer-managed keys for DBFS root](<../26_Security_compliance/customer_managed_keys_dbfs.md>)

Important

Do not disable `Storage account key access` for the storage account backing the DBFS root. Disabling this setting leads to unexpected behaviors and errors.
