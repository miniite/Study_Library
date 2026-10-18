---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/disable_dbfs_root_mounts/01_What_are_DBFS_root_and_mounts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable access to DBFS root and mounts in your existing Azure Databricks workspace - What are DBFS root and mounts?

[← overview](<_index.md>) · [What is being disabled? →](<02_What_is_being_disabled.md>) · section 1/5 of [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to disable access to Databricks File System (DBFS) root and mounts in your existing Azure Databricks workspace, ensuring that all access and governance is provided by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts](https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

DBFS is a distributed file system in Databricks workspaces accessible under the `dbfs:` URI scheme and used to interact with cloud-based storage. The `dbfs:` URI scheme is used to access several areas of storage in a workspace, including:

- **DBFS root**: The area accessible directly under the file system's root, for example, when you type `dbfs:/`. All workspace users can access the content created directly under the DBFS root, except content under one of the reserved prefixes below, each subject to special conditions. See [What is the DBFS root?](<../dbfs.md#dbfs-root>).
- **DBFS mounts**: A legacy approach to defining external cloud storage access, accessible under `dbfs:/mnt/<mount_name>`. See [Mount object storage](<../dbfs.md#mount-storage>).
- **Reserved Azure Databricks prefixes**: The prefix used by [Unity Catalog volumes](<../volumes/_index.md>), and other Azure Databricks system paths, such as `dbfs:/databricks-datasets/` and MLflow asset paths. For example, `dbfs:/Volumes/`.

All paths are also accessible using POSIX-style paths. See [Do I need to provide a URI scheme to access data?](<../files_9adc0c/_index.md>).

For more information about DBFS, including DBFS root and mounts, see [What is DBFS?](<../dbfs.md>)
