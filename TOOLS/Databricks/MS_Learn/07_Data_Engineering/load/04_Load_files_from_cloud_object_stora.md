---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/load/04_Load_files_from_cloud_object_stora"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data in pipelines - Load files from cloud object storage

[← Load from an existing table](<03_Load_from_an_existing_table.md>) · [Load data from a message bus →](<05_Load_data_from_a_message_bus.md>) · section 4/9 of [Load data in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Load data into Lakeflow pipelines from cloud object storage, message buses, databases, and custom Python sources, using Auto Loader and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/load](https://learn.microsoft.com/en-us/azure/databricks/ldp/load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends using Auto Loader in pipelines for most data ingestion tasks from cloud object storage or from files in a Unity Catalog volume. Auto Loader and pipelines are designed to incrementally and idempotently load ever-growing data as it arrives in cloud storage. See [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) and [Load data from object storage](<../sql_dev/_index.md>).

The following example reads data from cloud storage using Auto Loader.

### Python

```python
@dp.table
def customers():
  return (
    spark.readStream.format("cloudFiles")
      .option("cloudFiles.format", "json")
      .load("abfss://myContainer@myStorageAccount.dfs.core.windows.net/analysis/*/*/*.json")
  )
```

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE sales
  AS SELECT *
  FROM STREAM read_files(
    'abfss://myContainer@myStorageAccount.dfs.core.windows.net/analysis/*/*/*.json',
    format => "json"
  );
```

The following examples use Auto Loader to create datasets from CSV files in a Unity Catalog volume.

### Python

```python
@dp.table
def customers():
  return (
    spark.readStream.format("cloudFiles")
      .option("cloudFiles.format", "csv")
      .load("/Volumes/my_catalog/retail_org/customers/")
  )
```

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE customers
AS SELECT * FROM STREAM read_files(
  "/Volumes/my_catalog/retail_org/customers/",
  format => "csv"
)
```

Note

- If you use Auto Loader with file notifications and run a full refresh for your pipeline or streaming table, you must manually clean up your resources. You can use the [CloudFilesResourceManager](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode#cloud-resource-management) in a notebook to perform cleanup.
- To load files with Auto Loader in a Unity Catalog enabled pipeline, you must use [external locations](<../../06_Data_guides/cloud_storage/_index.md>). To learn more about using Unity Catalog with pipelines, see [Use Unity Catalog with pipelines](<../unity_catalog/_index.md>).

### Authenticate to cloud storage

Auto Loader uses Unity Catalog external locations to authenticate against cloud storage. You must configure an external location for the storage path you want to read from and grant the `READ FILES` privilege to the executing user.

To ingest from Azure Data Lake Storage, configure an external location backed by a storage credential that references a storage container. For more information, see [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>).
