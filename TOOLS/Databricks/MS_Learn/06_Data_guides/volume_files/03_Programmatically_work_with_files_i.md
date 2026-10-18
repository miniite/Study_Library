---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volume_files/03_Programmatically_work_with_files_i"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files in Unity Catalog volumes - Programmatically work with files in volumes

[← Use Catalog Explorer](<02_Use_Catalog_Explorer.md>) · [List and query files in volumes with SQL →](<04_List_and_query_files_in_volumes_wi.md>) · section 3/6 of [Work with files in Unity Catalog volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about how to manage files in Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Read and write files in volumes from all supported languages and workspace editors using the following format:

`/Volumes/catalog_name/schema_name/volume_name/path/to/files`

You interact with files in volumes in the same way that you interact with files in any cloud object storage location. That means that if you currently manage code that uses cloud URIs, DBFS mount paths, or DBFS root paths to interact with data or files, you can update your code to use volumes instead.

Note

Volumes are only used for non-tabular data. Databricks recommends registering tabular data using Unity Catalog tables and then reading and writing data using table names.

### Read and write data in volumes

Use Apache Spark, pandas, Spark SQL, and other OSS libraries to read and write data files in volumes.

The following examples demonstrate reading a CSV file stored in a volume:

#### Python

```python
df = spark.read.format("csv").load("/Volumes/catalog_name/schema_name/volume_name/data.csv")

display(df)
```

#### Pandas

```python
import pandas as pd

df = pd.read_csv('/Volumes/catalog_name/schema_name/volume_name/data.csv')

display(df)
```

#### SQL

```sql
SELECT * FROM csv.`/Volumes/catalog_name/schema_name/volume_name/data.csv`
```

### Utility commands for files in volumes

Databricks provides the following tools for managing files in volumes:

- The `dbutils.fs` submodule in Databricks Utilities. See [File system utility (dbutils.fs)](<../../23_Developers/databricks_utils/_index.md>).
- The `%fs` magic, which is an alias for `dbutils.fs`.
- The `%sh` magic, which allows bash command against volumes.

For an example of using these tools to download files from the internet, unzip files, and move files from ephemeral block storage to volumes, see [Download data from the internet](<../download_internet_files.md>).

You can also use OSS packages for file utility commands, such as the Python `os` module, as shown in the following example:

```python
import os

os.mkdir('/Volumes/catalog_name/schema_name/volume_name/directory_name')
```

### DataFrame checkpoints in volumes

You can use Unity Catalog volume paths to store [DataFrame checkpoints](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.checkpoint.html). DataFrame checkpoints truncate the execution plan of a DataFrame and save the contents to storage. This can improve performance for iterative algorithms and complex query plans by preventing excessively long lineages when reusing DataFrames.

Storing checkpoints in Unity Catalog volumes applies governance and access controls to your checkpoint data, helping you move away from unmanaged cloud storage paths.

#### Requirements

- Databricks Runtime 18.1 or above.
- Unity Catalog-enabled compute with either dedicated or standard access mode. DataFrame checkpoints in volumes are not supported on serverless compute.

#### Configure the checkpoint directory

The method for setting the checkpoint directory depends on the access mode of your compute:

##### Dedicated access mode

On compute with dedicated access mode, use `SparkContext.setCheckpointDir`:

```python
spark.checkpoint.dir=/Volumes/<catalog>/<schema>/<volume>/checkpoint
```

##### Standard access mode

On compute with standard access mode, use the `spark.checkpoint.dir` Spark configuration:

```python
spark.conf.set("spark.checkpoint.dir", "/Volumes/<catalog>/<schema>/<volume>/checkpoints")
```

#### Create a DataFrame checkpoint

After configuring the checkpoint directory, use `DataFrame.checkpoint()` to truncate the execution plan and save the data:

```python
df = spark.range(100).withColumn("doubled", col("id") * 2)
checkpointed_df = df.checkpoint()
```

Note

DataFrame checkpoints differ from Structured Streaming checkpoints. For information about storing streaming checkpoint data in volumes, see [Structured Streaming checkpoints](<../../22_Apache_Spark/checkpoints/_index.md>).
