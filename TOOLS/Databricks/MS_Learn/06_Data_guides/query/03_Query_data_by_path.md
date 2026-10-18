---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/query/03_Query_data_by_path"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query data - Query data by path

[← Query tables by name](<02_Query_tables_by_name.md>) · [Query data using all purpose compute or jobs compute →](<04_Query_data_using_all_purpose_compu.md>) · section 3/4 of [Query data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to query data from the lakehouse and external systems from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/](https://learn.microsoft.com/en-us/azure/databricks/query/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can query structured, semi-structured, and unstructured data using file paths. Most files on Azure Databricks are backed by cloud object storage. See [Work with files on Azure Databricks](<../files_9adc0c/_index.md>).

Databricks recommends configuring all access to cloud object storage using Unity Catalog and defining volumes for object storage locations that are directly queried. Volumes provide human-readable aliases to locations and files in cloud objects storage using catalog and schema names for the filepath. See [Connect to cloud object storage using Unity Catalog](<../cloud_storage/_index.md>).

The following examples demonstrate how to use Unity Catalog volume paths to read JSON data:

### SQL

```sql
SELECT * FROM json.`/Volumes/catalog_name/schema_name/volume_name/path/to/data`
```

### Python

```python
spark.read.format("json").load("/Volumes/catalog_name/schema_name/volume_name/path/to/data")
```

For cloud locations that aren't configured as Unity Catalog volumes, you can query data directly using URIs. You must configure access to cloud object storage to query data with URIs. See [Configure access to cloud object storage for Azure Databricks using legacy patterns](https://learn.microsoft.com/en-us/azure/databricks/archive/storage/connect-storage-index).

The following examples demonstrate how to use URIs to query JSON data in Azure Data Lake Storage, GCS, and S3:

### SQL

```sql
SELECT * FROM json.`abfss://container-name@storage-account-name.dfs.core.windows.net/path/to/data`;

SELECT * FROM json.`gs://bucket_name/path/to/data`;

SELECT * FROM json.`s3://bucket_name/path/to/data`;
```

### Python

```python
spark.read.format("json").load("abfss://container-name@storage-account-name.dfs.core.windows.net/path/to/data")

spark.read.format("json").load("gs://bucket_name/path/to/data")

spark.read.format("json").load("s3://bucket_name/path/to/data")
```

## Query data using SQL warehouses

Azure Databricks uses SQL warehouses for compute in the following interfaces:

- SQL editor
- Databricks SQL queries
- Dashboards
- SQL alerts

You can optionally use SQL warehouses with the following products:

- Databricks notebooks
- Databricks file editor
- Lakeflow Jobs

When you query data with SQL warehouses, you can use only SQL syntax. Other programming languages and APIs are not supported.

For workspaces that are enabled for Unity Catalog, SQL warehouses always use Unity Catalog to manage access to data sources.

Most queries that are run on SQL warehouses target tables. Queries that target data files should leverage Unity Catalog volumes to manage access to storage locations.

Using URIs directly in queries run on SQL warehouses can lead to unexpected errors.
