---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_60335b/04_Use_pipelines_to_incrementally_ing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ingestion/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest files as the FILE type - Use pipelines to incrementally ingest new files

[← Ingest files as FILE references](<03_Ingest_files_as_FILE_references.md>) · [Convert inline binary data to FILE references →](<05_Convert_inline_binary_data_to_FILE.md>) · section 4/5 of [Ingest files as the FILE type](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Ingest unstructured files such as documents, images, and audio into Azure Databricks tables as FILE references using SQL, table-valued functions, and Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ingestion/file](https://learn.microsoft.com/en-us/azure/databricks/ingestion/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To ingest new files as they arrive, use a streaming table in a Lakeflow pipeline that reads the source with `STREAM read_files(..., format => 'file')`. Each pipeline update processes only the files added after the last update. See [`read_files`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files) and [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>).

To incrementally stream files from a source such as Google Drive:

1. Set the pipeline's channel to `PREVIEW`. Ingesting `FILE` references in a pipeline requires the `PREVIEW` channel.
2. Define a streaming table that reads the source with `STREAM read_files(..., format => 'file')`, as in the following code:

   ### SQL

   ```sql
   CREATE STREAMING TABLE streaming_documents (
     path STRING,
     size BIGINT,
     modification_time TIMESTAMP,
     file FILE MANAGED
   )
   TBLPROPERTIES ('databricks.filespace-preview' = '/Volumes/my_catalog/my_schema/filespace/')
   AS SELECT *
     FROM STREAM read_files(
       'https://drive.google.com/drive/folders/my-folder-id',
       connection => 'my_gdrive_connection',
       format => 'file');
   ```

   ### Python

   ```python
   from pyspark import pipelines as dp

   @dp.table(
     name="streaming_documents",
     schema="path STRING, size BIGINT, modification_time TIMESTAMP, file FILE MANAGED",
     table_properties={"databricks.filespace-preview": "/Volumes/my_catalog/my_schema/filespace/"}
   )
   def streaming_documents():
     return (
       spark.readStream.format("cloudFiles")
         .option("cloudFiles.format", "file")
         .option("databricks.connection", "my_gdrive_connection")
         .load("https://drive.google.com/drive/folders/my-folder-id")
     )
   ```

### Apply updates and deletions with AUTO CDC

A streaming ingest adds new files but doesn't capture updates or deletions from the source. To apply those changes, read the source change feed with `AUTO CDC`.

Warning

Databricks recommends that you land the change data in a managed table first, as in the following example, then apply `AUTO CDC` to that table. Applying `AUTO CDC` directly to `STREAM read_files(..., readChangeFeed => true)` re-reads the source change feed for each downstream flow, which might increase processing costs.

Ingest the change feed in two steps. The following example ingests the change feed from SharePoint, then applies it to a target streaming table as SCD type 1:

1. Write the change data into a streaming table with managed files, as in the following code. Set `readChangeFeed => true` on `read_files` to return the change feed, which includes the `_file_id`, `_sequence`, and `_is_deleted` metadata columns.

   #### SQL

   ```sql
   CREATE OR REFRESH STREAMING TABLE documents_changes (
     _file_id STRING,
     _sequence BIGINT,
     _is_deleted BOOLEAN,
     path STRING,
     size BIGINT,
     modification_time TIMESTAMP,
     file FILE MANAGED
   )
   TBLPROPERTIES ('databricks.filespace-preview' = '/Volumes/my_catalog/my_schema/filespace/')
   AS SELECT *
     FROM STREAM read_files(
       'https://example.sharepoint.com/sites/my-site/',
       connection => 'my_sharepoint_connection',
       format => 'file',
       readChangeFeed => true);
   ```

   #### Python

   ```python
   from pyspark import pipelines as dp

   @dp.table(
     name="documents_changes",
     table_properties={"databricks.filespace-preview": "/Volumes/my_catalog/my_schema/filespace/"}
   )
   def documents_changes():
     return (
       spark.readStream.format("cloudFiles")
         .option("cloudFiles.format", "file")
         .option("databricks.connection", "my_sharepoint_connection")
         .option("cloudFiles.readChangeFeed", "true")
         .load("https://example.sharepoint.com/sites/my-site/")
     )
   ```
2. Use `AUTO CDC` to apply the changes from that table to a target streaming table, as in the following code. Use `_file_id` as the key, `_sequence` as the sequence column, and `_is_deleted` to identify deletions.

   #### SQL

   ```sql
   CREATE OR REFRESH STREAMING TABLE documents
     TBLPROPERTIES ('databricks.filespace-preview' = '/Volumes/my_catalog/my_schema/filespace/');

   CREATE FLOW documents_cdc AS AUTO CDC INTO
     documents
   FROM STREAM documents_changes
     KEYS (_file_id)
     APPLY AS DELETE WHEN _is_deleted = true
     SEQUENCE BY _sequence
     COLUMNS * EXCEPT (_is_deleted, _sequence)
     STORED AS SCD TYPE 1;
   ```

   #### Python

   ```python
   from pyspark import pipelines as dp
   from pyspark.sql.functions import col, expr

   dp.create_streaming_table(
     name="documents",
     table_properties={"databricks.filespace-preview": "/Volumes/my_catalog/my_schema/filespace/"}
   )

   dp.create_auto_cdc_flow(
     target = "documents",
     source = "documents_changes",
     keys = ["_file_id"],
     sequence_by = col("_sequence"),
     apply_as_deletes = expr("_is_deleted = true"),
     except_column_list = ["_is_deleted", "_sequence"],
     stored_as_scd_type = 1
   )
   ```
