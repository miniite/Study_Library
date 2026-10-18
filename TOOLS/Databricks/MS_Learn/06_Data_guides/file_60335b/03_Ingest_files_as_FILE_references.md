---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_60335b/03_Ingest_files_as_FILE_references"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ingestion/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest files as the FILE type - Ingest files as FILE references

[← Use `list_files` to discover files](<02_Use_list_files_to_discover_files.md>) · [Use pipelines to incrementally ingest new files →](<04_Use_pipelines_to_incrementally_ing.md>) · section 3/5 of [Ingest files as the FILE type](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Ingest unstructured files such as documents, images, and audio into Azure Databricks tables as FILE references using SQL, table-valued functions, and Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ingestion/file](https://learn.microsoft.com/en-us/azure/databricks/ingestion/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Select an ingestion approach based on where you store your files. To ingest files from an external source, copy them into managed storage as `FILE MANAGED`. To reference files already in a Unity Catalog volume without copying them, use `FILE EXTERNAL`.

### Ingest external source files as FILE MANAGED

To generate `FILE` references for files in a source such as SharePoint, Google Drive, or SFTP, ingest the files first and store them as `FILE MANAGED`. `FILE EXTERNAL` isn't supported for files stored outside volumes.

The following example ingests files from SharePoint into a `FILE MANAGED` table:

#### SQL

```sql
CREATE TABLE managed_documents (
  file_name STRING,
  path STRING,
  size BIGINT,
  modification_time TIMESTAMP,
  file FILE MANAGED
) USING DELTA
  TBLPROPERTIES ('databricks.filespace-preview' = '/Volumes/my_catalog/my_schema/filespace/');

INSERT INTO managed_documents
  SELECT _metadata.file_name, *
  FROM read_files(
    'https://example.sharepoint.com/sites/my-site/',
    connection => 'my_sharepoint_connection',
    format => 'file');
```

#### Python

```python
(spark.read.format("file")
  .option("databricks.connection", "my_sharepoint_connection")
  .load("https://example.sharepoint.com/sites/my-site/")
  .selectExpr("_metadata.file_name", "*")
  .writeTo("managed_documents").append())
```

#### Scala

```scala
spark.read.format("file")
  .option("databricks.connection", "my_sharepoint_connection")
  .load("https://example.sharepoint.com/sites/my-site/")
  .selectExpr("_metadata.file_name", "*")
  .writeTo("managed_documents").append()
```

### Ingest volume files as FILE EXTERNAL

To ingest files that already exist in a Unity Catalog volume, use a `CREATE TABLE AS SELECT` (CTAS) statement with `list_files`. This creates a table with a `FILE EXTERNAL` column that references each file in place, without copying its contents. The following example creates a `documents` table with the file name, metadata, and a `FILE` reference for each file:

```sql
CREATE TABLE documents AS
  SELECT _metadata.file_name, *
  FROM list_files('/Volumes/my_catalog/my_schema/raw_files/');
```
