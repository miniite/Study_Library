---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/disable_dbfs_root_mounts/04_Alternatives_to_DBFS_root_and_moun"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable access to DBFS root and mounts in your existing Azure Databricks workspace - Alternatives to DBFS root and mounts

[← What is not affected?](<03_What_is_not_affected.md>) · [Disable DBFS root and mounts →](<05_Disable_DBFS_root_and_mounts.md>) · section 4/5 of [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to disable access to Databricks File System (DBFS) root and mounts in your existing Azure Databricks workspace, ensuring that all access and governance is provided by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts](https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you disable DBFS root and mounts, migrate any file-based workflows that depend on them to Unity Catalog-governed storage. Unity Catalog provides a governed alternative for each legacy DBFS use case, adding the access control, auditing, and lineage that DBFS root and mounts lack.

The following table maps each legacy DBFS use case to its recommended alternative:

| Legacy DBFS use case | Recommended alternative | Description |
| --- | --- | --- |
| Storing non-tabular data files in the DBFS root | Unity Catalog volumes | Volumes govern access to files in cloud object storage and replace ungoverned DBFS root storage. See [What are Unity Catalog volumes?](<../volumes/_index.md>). |
| Storing code, libraries, and small files in the DBFS root | Workspace files | Workspace files store notebooks, source code, and small data files alongside your other workspace assets. See [What are workspace files?](<../workspace.md>). |
| Accessing external cloud storage through DBFS mounts | Unity Catalog external locations | External locations govern access to cloud storage paths and replace DBFS mounts. See [Connect to cloud object storage using Unity Catalog](<../cloud_storage/_index.md>). |

To create an external location for cloud storage that you previously accessed through a mount, see [Connect to cloud object storage using Unity Catalog](<../cloud_storage/_index.md>). To add your existing data to an external location, see [Add existing data to external locations](<../unity_catalog.md#add-existing-data-to-external-locations>). For broader guidance on moving a workspace to Unity Catalog, see [Migrate your account to UC-only workspaces](<../../27_Unity_Catalog/uc_only_migration.md>).

## When can you disable DBFS root and mounts?

You can disable DBFS at any time. However, if existing workflows still depend on it, they can break. Databricks recommends disabling DBFS root and mounts in non-critical environments only after:

- You’ve migrated all workflows that rely on DBFS root or mounts to Unity Catalog volumes, external locations, or workspace files.
- You’ve upgraded all jobs and clusters to Databricks Runtime 13.3 LTS or above.

Note

Before proceeding, you can use the [observability scripts](https://github.com/databrickslabs/sandbox/tree/main/dbfs-scanner) to scan for remaining DBFS root and mounts usage.
