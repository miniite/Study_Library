---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/files_9adc0c/05_Work_with_files_in_DBFS_mounts_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files on Azure Databricks - Work with files in DBFS mounts and DBFS root

[← Work with files in cloud object storage](<04_Work_with_files_in_cloud_object_st.md>) · [Work with files in ephemeral storage attached to the driver node →](<06_Work_with_files_in_ephemeral_stora.md>) · section 5/6 of [Work with files on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about options for working with files on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/](https://learn.microsoft.com/en-us/azure/databricks/files/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Both DBFS root and DBFS mounts are deprecated and not recommended by Databricks. New accounts are provisioned without access to these features. Databricks recommends using Unity Catalog [volumes](<../volumes/_index.md>), [external locations](<../cloud_storage/_index.md>), or [workspace files](<_index.md>) instead.

| Tool | Example |
| --- | --- |
| Apache Spark | `spark.read.format("json").load("/mnt/path/to/data.json").show()` |
| Spark SQL and Databricks SQL | `` SELECT * FROM json.`/mnt/path/to/data.json`; `` |
| Databricks file system utilities | `dbutils.fs.ls("/mnt/path")` `%fs ls /mnt/path` |
| Databricks CLI | `databricks fs cp dbfs:/mnt/path/to/remote/file /path/to/local/file` |
| Databricks REST API | `POST https://<host>/api/2.0/dbfs/delete --data '{ "path": "/tmp/HelloWorld.txt" }'` |
| Bash shell commands | `%sh curl http://<address>/text.zip > /dbfs/mnt/tmp/text.zip` |
| Library installs | `%pip install /dbfs/mnt/path/to/my_library.whl` |
| Pandas | `df = pd.read_csv('/dbfs/mnt/path/to/data.csv')` |
| OSS Python | `os.listdir('/dbfs/mnt/path/to/directory')` |

Note

The `dbfs:/` scheme is required when working with the Databricks CLI.
