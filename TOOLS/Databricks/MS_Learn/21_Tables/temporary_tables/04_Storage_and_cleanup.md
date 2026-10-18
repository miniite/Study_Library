---
id: "TOOLS/Databricks/MS_Learn/21_Tables/temporary_tables/04_Storage_and_cleanup"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Temporary tables in Databricks SQL and Databricks Runtime - Storage and cleanup

[← Modify temporary tables](<03_Modify_temporary_tables.md>) · [Limitations →](<05_Limitations.md>) · section 4/6 of [Temporary tables in Databricks SQL and Databricks Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Temporary tables in Databricks SQL and Databricks Runtime store session-scoped data without creating permanent catalog objects. Data persists for up to 7 days or until the session ends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables](https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks manages temporary table storage automatically. Data persists in cloud storage, with the specific storage location depending on your workspace type:

- **Serverless workspaces**: Temporary table data is stored in [default storage](<../../25_Administration/default_storage.md>). If you have configured a customer-managed key for managed services, temporary table data uses that key. For more information, see [Customer-managed keys for encryption](<../../26_Security_compliance/customer_managed_keys.md>).

- **Classic workspaces**: Temporary table data is stored in the workspace storage bucket that is [configured at workspace creation time](<../../25_Administration/create_workspace.md>). You can configure encryption at the storage bucket level.

When a temporary table becomes inaccessible (when the session ends or the seven-day limit is reached), you can no longer query the data. Azure Databricks automatically reclaims the storage in the background. This includes cases where the session ends due to disconnection or unexpected cluster shutdown. Cleanup typically completes within a few days.

## Isolation and privileges

Any user can create temporary tables. You don't need `CREATE TABLE` privileges on a catalog or schema in Unity Catalog.

Temporary tables provide session-level isolation. Each temporary table exists only within the session that created it. No other users can read, modify, or detect the existence of your temporary tables.

You can create a temporary table with the same name as an existing permanent table without collision. For details about how Azure Databricks resolves table names, see [Query temporary tables](#query).

Temporary tables share a namespace with temporary views. You can't create both a temporary table and a temporary view with the same name in the same session.
