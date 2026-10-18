---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unity_catalog/06_Ingest_data_into_a_Unity_Catalog_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Unity Catalog with pipelines - Ingest data into a Unity Catalog pipeline

[← Write tables to Unity Catalog from a pipeline](<05_Write_tables_to_Unity_Catalog_from.md>) · [Share materialized views →](<07_Share_materialized_views.md>) · section 6/9 of [Use Unity Catalog with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Configure Lakeflow pipelines with Unity Catalog: requirements, Unity Catalog and Hive metastore sources, permissions, lineage, and row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your pipeline configured to use Unity Catalog can read data from:

- Unity Catalog managed and external tables, views, materialized views and streaming tables.
- Hive metastore tables and views.
- Auto Loader using the `read_files()` function to read from Unity Catalog external locations.
- Apache Kafka and Amazon Kinesis.

The following are examples of reading from Unity Catalog and Hive metastore tables.

### Batch ingestion from a Unity Catalog table

#### SQL

```sql
CREATE OR REFRESH MATERIALIZED VIEW
  table_name
AS SELECT
  *
FROM
  my_catalog.my_schema.table1;
```

#### Python

```python
@dp.materialized_view
def table_name():
  return spark.read.table("my_catalog.my_schema.table")
```

### Stream changes from a Unity Catalog table

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE
  table_name
AS SELECT
  *
FROM
  STREAM(my_catalog.my_schema.table1);
```

#### Python

```python
@dp.table
def table_name():
  return spark.readStream.table("my_catalog.my_schema.table")
```

### Ingest data from Hive metastore

A pipeline that uses Unity Catalog can read data from Hive metastore tables using the `hive_metastore` catalog:

#### SQL

```sql
CREATE OR REFRESH MATERIALIZED VIEW
  table_name
AS SELECT
  *
FROM
  <hms_federation_catalog>.some_schema.table;
```

#### Python

```python
@dp.materialized_view
def table3():
  return spark.read.table("<hms_federation_catalog>.some_schema.table")
```

### Ingest data from Auto Loader

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE table_name
AS SELECT *
FROM STREAM read_files(
  "/path/to/uc/external/location",
  format => "json"
)
```

#### Python

```python
@dp.table(table_properties={"quality": "bronze"})
def table_name():
  return (
     spark.readStream.format("cloudFiles")
     .option("cloudFiles.format", "json")
     .load(f"{path_to_uc_external_location}")
 )
```
