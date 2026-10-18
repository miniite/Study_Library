---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/disable_dbfs_root_mounts/03_What_is_not_affected"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable access to DBFS root and mounts in your existing Azure Databricks workspace - What is not affected?

[← What is being disabled?](<02_What_is_being_disabled.md>) · [Alternatives to DBFS root and mounts →](<04_Alternatives_to_DBFS_root_and_moun.md>) · section 3/5 of [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to disable access to Databricks File System (DBFS) root and mounts in your existing Azure Databricks workspace, ensuring that all access and governance is provided by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts](https://learn.microsoft.com/en-us/azure/databricks/dbfs/disable-dbfs-root-mounts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `dbfs:` URI scheme remains central to Azure Databricks, and disabling DBFS root and DBFS mounts does not disable the `dbfs:` URI itself. The following continue to work as expected:

- **Unity Catalog volumes**: Volumes remain accessible using the `dbfs:/Volumes` prefix and the POSIX-style `/Volumes` path. See [Do I need to provide a URI scheme to access data?](<../files_9adc0c/_index.md>) and [What are Unity Catalog volumes?](<../volumes/_index.md>) for more information. See [Connect to a DBFS root external location (legacy)](<../external_locations_dbfs_root.md>).
- **System Paths**: read-only datas remain accessible using `dbfs:/databricks-datasets/` and other Azure Databricks system paths, such as the MLflow resource paths.
- **Internal workspace system data**: This includes content generated automatically by Azure Databricks, such as notebook revisions, job run details, command results, and Spark logs. See [Workspace storage](<../../17_Architecture/high_level_architecture.md#storage>).

Note

Pre-existing data under the DBFS root and mounts are not deleted. If DBFS root and mounts are re-enabled using the workspace-level [Disable DBFS root and mounts](#disable-dbfs-root-mounts) setting, the data becomes accessible again.

Here are some examples of paths that remain accessible and are not impacted by the DBFS root and mounts disablement:

| Category | Path | Description |
| --- | --- | --- |
| **Unity Catalog Volumes** | `dbfs:/Volumes/<catalog>/<schema>/<volume>/<path>/<file_name>` | Reserved for UC Volumes and accessible only through UC-specific APIs and subject to UC governance rules. For more information, see [Path for accessing files in a volume](<../volumes/_index.md>). |
| **System Path** | `dbfs:/databricks/mlflow-registry dbfs:/databricks/mlflow-tracking` | Read-only paths pointing to content written by Azure Databricks' internal APIs in [Workspace system data](<../../17_Architecture/high_level_architecture.md#storage>). |
| **System Path** | `dbfs:/databricks-datasets/` | A read-only collection of datasets mounted by default in Azure Databricks workspaces. See [Browse DBFS mounted Databricks datasets](<../databricks_datasets.md#browse-dbfs-mounted-databricks-datasets>). |

The `dbfs:` prefix (URI scheme) is optional and can be omitted in most cases. See [Do I need to provide a URI scheme to access data?](<../files_9adc0c/_index.md>).
