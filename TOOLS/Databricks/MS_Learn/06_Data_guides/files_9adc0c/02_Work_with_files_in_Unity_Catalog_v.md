---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/files_9adc0c/02_Work_with_files_in_Unity_Catalog_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files on Azure Databricks - Work with files in Unity Catalog volumes

[← Do I need to provide a URI scheme to access data?](<01_Do_I_need_to_provide_a_URI_scheme.md>) · [Work with workspace files →](<03_Work_with_workspace_files.md>) · section 2/6 of [Work with files on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about options for working with files on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/](https://learn.microsoft.com/en-us/azure/databricks/files/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends using Unity Catalog volumes to configure access to non-tabular data files stored in cloud object storage. For complete documentation about managing files in volumes, including detailed instructions and best practices, see [Work with files in Unity Catalog volumes](<../volume_files/_index.md>).

The following examples show common operations using different tools and interfaces:

| Tool | Example |
| --- | --- |
| Apache Spark | `spark.read.format("json").load("/Volumes/my_catalog/my_schema/my_volume/data.json").show()` |
| Spark SQL and Databricks SQL | `` SELECT * FROM csv.`/Volumes/my_catalog/my_schema/my_volume/data.csv`; `` `LIST '/Volumes/my_catalog/my_schema/my_volume/';` |
| Databricks file system utilities | `dbutils.fs.ls("/Volumes/my_catalog/my_schema/my_volume/")` `%fs ls /Volumes/my_catalog/my_schema/my_volume/` |
| Databricks CLI | `databricks fs cp /path/to/local/file dbfs:/Volumes/my_catalog/my_schema/my_volume/` |
| Databricks REST API | `POST https://<databricks-instance>/api/2.1/jobs/create` `{"name": "A multitask job", "tasks": [{..."libraries": [{"jar": "/Volumes/dev/environment/libraries/logging/Logging.jar"}],},...]}` |
| Bash shell commands | `%sh curl http://<address>/text.zip -o /Volumes/my_catalog/my_schema/my_volume/tmp/text.zip` |
| Library installs | `%pip install /Volumes/my_catalog/my_schema/my_volume/my_library.whl` |
| Pandas | `df = pd.read_csv('/Volumes/my_catalog/my_schema/my_volume/data.csv')` |
| OSS Python | `os.listdir('/Volumes/my_catalog/my_schema/my_volume/path/to/directory')` |

For information about volumes limitations and workarounds, see [Limitations of working with files in volumes](<../volume_files/_index.md>).
