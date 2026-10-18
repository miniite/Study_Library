---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/files_9adc0c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files on Azure Databricks

**Learn page, split into 6 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about options for working with files on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/](https://learn.microsoft.com/en-us/azure/databricks/files/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks has multiple utilities and APIs for interacting with files in the following locations:

- Unity Catalog volumes
- Workspace files
- Cloud object storage
- DBFS mounts and DBFS root
- Ephemeral storage attached to the driver node of the cluster

This article has examples for interacting with files in these locations for the following tools:

- Apache Spark
- Spark SQL and Databricks SQL
- Databricks file system utilities (`dbutils.fs` or `%fs`)
- Databricks CLI
- Databricks REST API
- Bash shell commands (`%sh`)
- Notebook-scoped library installs using `%pip`
- pandas
- OSS Python file management and processing utilities

Important

Some operations in Databricks, especially those using Java or Scala libraries, run as JVM processes, for example:

- Specifying a JAR file dependency using `--jars` in Spark configurations
- Calling `cat` or `java.io.File` in Scala notebooks
- Custom data sources, such as `spark.read.format("com.mycompany.datasource")`
- Libraries that load files using Java’s `FileInputStream` or `Paths.get()`

These operations do not support reading from or writing to Unity Catalog volumes or workspace files using standard file paths, such as `/Volumes/my-catalog/my-schema/my-volume/my-file.csv`. If you need to access volume files or workspace files from JAR dependencies or JVM-based libraries, copy the files first to compute local storage using Python or `%sh` commands, such as `%sh mv.`. Do not use `%fs` and `dbutils.fs` which use the JVM. To access files already copied locally, use language-specific commands such as Python `shutil` or use `%sh` commands. If a file needs to be present during cluster start, use an init script to move the file first. See [What are init scripts?](<../../18_Compute/init_scripts.md>).

## Sections (read in order)

1. [Do I need to provide a URI scheme to access data?](<01_Do_I_need_to_provide_a_URI_scheme.md>)
2. [Work with files in Unity Catalog volumes](<02_Work_with_files_in_Unity_Catalog_v.md>)
3. [Work with workspace files](<03_Work_with_workspace_files.md>)
4. [Work with files in cloud object storage](<04_Work_with_files_in_cloud_object_st.md>)
5. [Work with files in DBFS mounts and DBFS root](<05_Work_with_files_in_DBFS_mounts_and.md>)
6. [Work with files in ephemeral storage attached to the driver node](<06_Work_with_files_in_ephemeral_stora.md>)
