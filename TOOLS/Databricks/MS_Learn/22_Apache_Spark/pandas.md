---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/pandas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pandas/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Can you use pandas on Azure Databricks?

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/pandas/)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover options for working with pandas on Azure Databricks. Use DataFrames, convert to PySpark, and apply functions with Arrow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pandas/](https://learn.microsoft.com/en-us/azure/databricks/pandas/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Runtime includes pandas as one of the standard Python packages, allowing you to create and leverage pandas DataFrames in Databricks notebooks and jobs.

In Databricks Runtime 10.4 LTS and above, [Pandas API on Spark](<pandas_on_spark.md>) provides familiar pandas commands on top of PySpark DataFrames. You can also [convert DataFrames between pandas and PySpark](<pyspark_pandas_conversion.md>).

Apache Spark includes Arrow-optimized execution of Python logic in the form of [pandas function APIs](<pandas_function_apis.md>), which allow users to apply pandas transformations directly to PySpark DataFrames. Apache Spark also supports [pandas UDFs](<../23_Developers/pandas/_index.md>), which use similar Arrow-optimizations for arbitrary user functions defined in Python.

## Where does pandas store data on Azure Databricks?

You can use pandas to store data in many different locations on Azure Databricks. Your ability to store and load data from some locations depends on configurations set by workspace administrators.

Note

Databricks recommends storing production data on cloud object storage. See [Connect to Azure Data Lake Storage and Blob Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).

If you're in a Unity Catalog-enabled workspace, you can access cloud storage with external locations. See [Overview of external locations](<../06_Data_guides/cloud_storage/_index.md>).

For quick exploration and data without sensitive information, you can save data using Unity Catalog volumes or relative paths, as in the following examples.

```python
import pandas as pd

df = pd.DataFrame([["a", 1], ["b", 2], ["c", 3]])

df.to_csv("/Volumes/my_catalog/my_schema/my_volume/volume_test.csv")
df.to_csv("./relative_path_test.csv")
df.to_csv("/dbfs/tmp/dbfs_test.csv") # DBFS is deprecated.
```

You can explore files written to a volume with the `%fs` magic command:

```bash
%fs ls /Volumes/my_catalog/my_schema/my_volume
```

Note

If you're using compute that still supports DBFS, note that pandas uses POSIX-style paths, such as `/dbfs/...`, and cannot read `dbfs:/...` paths directly. To read a DBFS file with pandas on compute that supports DBFS FUSE, replace the `dbfs:/` scheme with `/dbfs/`.

When you save to a relative path, the location of your file depends on where you execute your code. If you're using a Databricks notebook, your data file saves to the volume storage attached to the driver of your cluster. Data stored in this location is permanently deleted when the cluster terminates. If you're using [Databricks Git folders](<../23_Developers/repos.md>) with arbitrary file support enabled, your data saves to the root of your current project. In either case, you can explore the files written using the `%sh` magic command, which allows simple bash operations relative to your current root directory, as in the following example:

```bash
%sh ls
```

For more information on how Azure Databricks stores various files, see [Work with files on Azure Databricks](<../06_Data_guides/files_9adc0c/_index.md>).

## How do you load data with pandas on Azure Databricks?

Azure Databricks provides a number of options to facilitate uploading data to the workspace for exploration. The preferred method to load data with pandas varies depending on how you load your data to the workspace.

If you have small data files stored alongside notebooks on your local machine, you can upload your data and code together with [Git folders](<../06_Data_guides/workspace.md>). You can then use relative paths to load data files.

Azure Databricks provides extensive [UI-based options for data loading](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table). Most of these options store your data as Delta tables. You can [read a Delta table](<../21_Tables/tutorial/_index.md>) to a Spark DataFrame, and then [convert that to a pandas DataFrame](<pyspark_pandas_conversion.md>).

If you have saved data files using Unity Catalog volumes or relative paths, you can reload those data files from the same location. The following code provides an example:

```python
import pandas as pd

df = pd.read_csv("/Volumes/my_catalog/my_schema/my_volume/volume_test.csv")
df = pd.read_csv("./relative_path_test.csv")
df = pd.read_csv("/dbfs/tmp/dbfs_test.csv") # DBFS is deprecated.
```

You can load data directly from [Azure Data Lake Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage) using pandas and a fully qualified URL. You need to provide cloud credentials to access cloud data. The Python packages `fsspec` and `adlfs` must also be installed.

```python
df = pd.read_csv(
  f"abfss://{container}@{storage_account}.dfs.core.windows.net/{file_path}",
  storage_options={
    "sas_token": sas_token_value
  }
)
```
