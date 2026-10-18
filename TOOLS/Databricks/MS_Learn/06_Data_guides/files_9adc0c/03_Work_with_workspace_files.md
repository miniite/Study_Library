---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/files_9adc0c/03_Work_with_workspace_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files on Azure Databricks - Work with workspace files

[← Work with files in Unity Catalog volumes](<02_Work_with_files_in_Unity_Catalog_v.md>) · [Work with files in cloud object storage →](<04_Work_with_files_in_cloud_object_st.md>) · section 3/6 of [Work with files on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about options for working with files on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/](https://learn.microsoft.com/en-us/azure/databricks/files/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks [workspace files](<../workspace.md>) are the files in a workspace, stored in the [workspace storage account](<../../17_Architecture/high_level_architecture.md#storage>). You can use workspace files to store and access files such as notebooks, source code files, data files, and other workspace assets.

Important

Because workspace files have [size restrictions](<../workspace.md#file-size>), Databricks recommends only storing small data files here primarily for development and testing. For recommendations on where to store other file types, see [File types](<../files_recommendations.md#file-types>).

| Tool | Example |
| --- | --- |
| Apache Spark | `spark.read.format("json").load("file:/Workspace/Users/<user-folder>/data.json").show()` |
| Spark SQL and Databricks SQL | `` SELECT * FROM json.`file:/Workspace/Users/<user-folder>/file.json`; `` |
| Databricks file system utilities | `dbutils.fs.ls("file:/Workspace/Users/<user-folder>/")` `%fs ls file:/Workspace/Users/<user-folder>/` |
| Databricks CLI | `databricks workspace list` |
| Databricks REST API | `POST https://<databricks-instance>/api/2.0/workspace/delete` `{"path": "/Workspace/Shared/code.py", "recursive": "false"}` |
| Bash shell commands | `%sh curl http://<address>/text.zip -o /Workspace/Users/<user-folder>/text.zip` |
| Library installs | `%pip install /Workspace/Users/<user-folder>/my_library.whl` |
| Pandas | `df = pd.read_csv('/Workspace/Users/<user-folder>/data.csv')` |
| OSS Python | `os.listdir('/Workspace/Users/<user-folder>/path/to/directory')` |

Note

The `file:/` schema is required when working with Databricks Utilities, Apache Spark, or SQL.

In workspaces where DBFS root and mounts are disabled, you can also use `dbfs:/Workspace` to access workspace files with Databricks utilities. This requires Databricks Runtime 13.3 LTS or above. See [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<../disable_dbfs_root_mounts/_index.md>).

For the limitations in working with workspace files, see [Limitations](<../workspace.md#limits>).

### Where do deleted workspace files go?

Deleting a workspace file sends it to the trash. You can recover or permanently delete files from the trash using the UI.

See [Delete an object](<../../05_Workspace_UI/workspace_objects.md#delete-object>).
