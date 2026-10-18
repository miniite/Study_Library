---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/disable_dbfs_root_mounts/02_What_is_being_disabled"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable access to DBFS root and mounts in your existing Azure Databricks workspace - What is being disabled?

[← What are DBFS root and mounts?](<01_What_are_DBFS_root_and_mounts.md>) · [What is not affected? →](<03_What_is_not_affected.md>) · section 2/5 of [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to disable access to Databricks File System (DBFS) root and mounts in your existing Azure Databricks workspace, ensuring that all access and governance is provided by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts](https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you disable DBFS root and mounts:

- All access to DBFS root and mounts in existing workspaces is disabled and blocked across all interfaces (UI, APIs, CLI, FUSE).
- Attempts to read or write files from the DBFS root and mounts fail with an error. For example, the error message **Public DBFS root is disabled**.
- The DBFS browser and the **Upload to DBFS** option are no longer accessible from the UI. Jobs, notebooks, or scripts that reference DBFS root and mounts fail unless the setting is reverted.
- The DBFS option is no longer accessible from common features like:
  - Cluster libraries
  - Cluster log delivery
  - MLflow tracking/model registry (non-UC)
  - AutoML experiments
  - Lakeflow pipelines
- Static notebook file embedding using `/files` fails with a 500 error. See [Embed static images in notebooks](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/filestore#static-images).
- Mount/unmount operations are blocked.
- [FileStore](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/filestore) operations are blocked.
- Disabling the DBFS root and mounts in your workspace also disables [Databricks Runtime versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) below 13.3 LTS.

Note

In DBFS-disabled workspaces, the `dbfs:/Workspace` path provides access to files in the workspace filesystem. This requires Databricks Runtime 13.3 LTS or above.
