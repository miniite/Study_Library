---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/files_9adc0c/06_Work_with_files_in_ephemeral_stora"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files on Azure Databricks - Work with files in ephemeral storage attached to the driver node

[← Work with files in DBFS mounts and DBFS root](<05_Work_with_files_in_DBFS_mounts_and.md>) · [overview ↑](<_index.md>) · section 6/6 of [Work with files on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about options for working with files on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/](https://learn.microsoft.com/en-us/azure/databricks/files/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The ephemeral storage attached to the driver node is block storage with built-in POSIX-based path access. Any data stored in this location disappears when a cluster terminates or restarts.

| Tool | Example |
| --- | --- |
| Apache Spark | Not supported |
| Spark SQL and Databricks SQL | Not supported |
| Databricks file system utilities | `dbutils.fs.ls("file:/path")` `%fs ls file:/path` |
| Databricks CLI | Not supported |
| Databricks REST API | Not supported |
| Bash shell commands | `%sh curl http://<address>/text.zip > /tmp/text.zip` |
| Library installs | Not supported |
| Pandas | `df = pd.read_csv('/path/to/data.csv')` |
| OSS Python | `os.listdir('/path/to/directory')` |

Note

The `file:/` schema is required when working with Databricks Utilities.

### Move data from ephemeral storage to volumes

You might want to access data downloaded or saved to ephemeral storage using Apache Spark. Because ephemeral storage is attached to the driver and Spark is a distributed processing engine, not all operations can directly access data here. Suppose you must move data from the driver filesystem to Unity Catalog volumes. In that case, you can copy files using [magic commands](<../../20_Notebooks/notebooks_code/_index.md>) or the [Databricks utilities](<../../23_Developers/databricks_utils/_index.md>), as in the following examples:

```python
dbutils.fs.cp ("file:/<path>", "/Volumes/<catalog>/<schema>/<volume>/<path>")
```

```bash
%sh cp /<path> /Volumes/<catalog>/<schema>/<volume>/<path>
```

```bash
%fs cp file:/<path> /Volumes/<catalog>/<schema>/<volume>/<path>
```
