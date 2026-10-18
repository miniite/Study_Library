---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/disable_dbfs_root_mounts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable access to DBFS root and mounts in your existing Azure Databricks workspace

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to disable access to Databricks File System (DBFS) root and mounts in your existing Azure Databricks workspace, ensuring that all access and governance is provided by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts](https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to disable access to the legacy [Databricks Filesystem (DBFS) root](<../dbfs.md#dbfs-root>) and [mounts](<../dbfs.md#mount-object-storage>) in existing Azure Databricks workspaces. To disable DBFS root and mounts at the account level for new workspaces, use the [Disable legacy features](<../../25_Administration/legacy_features.md>) account setting.

After you've migrated your file-based workflows to Unity Catalog volumes, external locations, or workspace files, you can prevent users from uploading, modifying, or accessing data in DBFS root and DBFS mounts. Disabling DBFS root and mounts enhances your security posture by removing access to shared storage that is not governed by Unity Catalog.

## Sections (read in order)

1. [What are DBFS root and mounts?](<01_What_are_DBFS_root_and_mounts.md>)
2. [What is being disabled?](<02_What_is_being_disabled.md>)
3. [What is not affected?](<03_What_is_not_affected.md>)
4. [Alternatives to DBFS root and mounts](<04_Alternatives_to_DBFS_root_and_moun.md>)
5. [Disable DBFS root and mounts](<05_Disable_DBFS_root_and_mounts.md>)
