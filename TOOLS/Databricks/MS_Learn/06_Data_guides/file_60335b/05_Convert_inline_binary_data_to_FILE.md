---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_60335b/05_Convert_inline_binary_data_to_FILE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ingestion/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest files as the FILE type - Convert inline binary data to FILE references

[← Use pipelines to incrementally ingest new files](<04_Use_pipelines_to_incrementally_ing.md>) · [overview ↑](<_index.md>) · section 5/5 of [Ingest files as the FILE type](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Ingest unstructured files such as documents, images, and audio into Azure Databricks tables as FILE references using SQL, table-valued functions, and Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ingestion/file](https://learn.microsoft.com/en-us/azure/databricks/ingestion/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a table already stores file contents as inline binary data, use [`create_file` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/create_file) to write that data to storage and produce a `FILE` reference.

The following examples use a user generated table, `raw_documents`, with a `name` column and a `content` column that holds the binary data.

### Write binary data to managed storage as FILE MANAGED

To store the files as managed files, call `create_file` with just the binary content. When you omit `destination_path`, Unity Catalog uploads the content to the managed storage location:

#### SQL

```sql
CREATE TABLE managed_documents (name STRING, file FILE MANAGED) USING DELTA
  TBLPROPERTIES ('databricks.filespace-preview' = '/Volumes/my_catalog/my_schema/filespace/');

INSERT INTO managed_documents (name, file)
  SELECT name, create_file(content => content)
  FROM raw_documents;
```

#### Python

```python
(spark.read.table("raw_documents")
  .selectExpr("name", "create_file(content => content) AS file")
  .writeTo("managed_documents").append())
```

#### Scala

```scala
spark.read.table("raw_documents")
  .selectExpr("name", "create_file(content => content) AS file")
  .writeTo("managed_documents").append()
```

### Write binary data to a volume as FILE EXTERNAL

To write the files to a Unity Catalog volume as external files instead, pass a `destination_path` to `create_file`, as in the following code:

#### SQL

```sql
CREATE TABLE documents (name STRING, file FILE EXTERNAL) USING DELTA;

INSERT INTO documents (name, file)
  SELECT
    name,
    create_file(
      content => content,
      destination_path => '/Volumes/my_catalog/my_schema/my_volume/' || name
    )
  FROM raw_documents;
```

#### Python

```python
(spark.read.table("raw_documents")
  .selectExpr(
    "name",
    "create_file(content => content, destination_path => '/Volumes/my_catalog/my_schema/my_volume/' || name) AS file")
  .writeTo("documents").append())
```

#### Scala

```scala
spark.read.table("raw_documents")
  .selectExpr(
    "name",
    "create_file(content => content, destination_path => '/Volumes/my_catalog/my_schema/my_volume/' || name) AS file")
  .writeTo("documents").append()
```

## Next steps

- [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type)
- [FILE type and unstructured data](<../file/_index.md>)
- [Tutorial: Build a file-processing pipeline with the FILE type](<../../07_Data_Engineering/tutorial_file_pipelines/_index.md>)
- Learn more about Auto Loader. See [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).
