---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/files_9adc0c/04_Work_with_files_in_cloud_object_st"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files on Azure Databricks - Work with files in cloud object storage

[← Work with workspace files](<03_Work_with_workspace_files.md>) · [Work with files in DBFS mounts and DBFS root →](<05_Work_with_files_in_DBFS_mounts_and.md>) · section 4/6 of [Work with files on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about options for working with files on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/](https://learn.microsoft.com/en-us/azure/databricks/files/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends using Unity Catalog volumes to configure secure access to files in cloud object storage. You must configure permissions if you choose to access data directly in cloud object storage using URIs. See  [Managed and external volumes](<../../27_Unity_Catalog/best_practices_4be761/_index.md>).

The following examples use URIs to access data in cloud object storage:

| Tool | Example |
| --- | --- |
| Apache Spark | `spark.read.format("json").load("abfss://container-name@storage-account-name.dfs.core.windows.net/path/file.json").show()` |
| Spark SQL and Databricks SQL | `` SELECT * FROM csv.`abfss://container-name@storage-account-name.dfs.core.windows.net/path/file.json`; `` `LIST 'abfss://container-name@storage-account-name.dfs.core.windows.net/path';` |
| Databricks file system utilities | `dbutils.fs.ls("abfss://container-name@storage-account-name.dfs.core.windows.net/path/")` `%fs ls abfss://container-name@storage-account-name.dfs.core.windows.net/path/` |
| Databricks CLI | Not supported |
| Databricks REST API | Not supported |
| Bash shell commands | Not supported |
| Library installs | `%pip install abfss://container-name@storage-account-name.dfs.core.windows.net/path/to/library.whl` |
| Pandas | Not supported |
| OSS Python | Not supported |
