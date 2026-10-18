---
id: "TOOLS/Databricks/MS_Learn/21_Tables/custom_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/custom-metadata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enrich tables with custom metadata

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/custom-metadata)

<!-- explainer:start -->
> **From Microsoft Learn** - Add comments, tags, and commit metadata to Azure Databricks tables to improve data discovery. Use AI to generate column and table comments, or set custom metadata strings in the transaction log on write.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/custom-metadata](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/custom-metadata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends that you always create comments for tables and columns in tables. You can generate these comments using AI. See [Add AI-generated comments to Unity Catalog objects](<../06_Data_guides/ai_comments.md>).

Unity Catalog also has the ability to tag data. See [Apply tags to Unity Catalog securable objects](<../06_Data_guides/tags/_index.md>).

Log messages for individual commits to tables in a field in the transaction log.

## Set user-defined commit metadata

Specify user-defined strings as metadata in commits using the DataFrameWriter option `userMetadata`. You can use this option with any write mode, including `append` and `overwrite`. This user-defined metadata is readable in the `DESCRIBE HISTORY` operation. For more information, see [Table history schema and operation metrics](<history_schema/_index.md>).

### SQL

For Delta tables:

```sql
SET spark.databricks.delta.commitInfo.userMetadata=overwrite-comment
INSERT OVERWRITE target_table SELECT * FROM data_source
```

For Iceberg tables:

```sql
SET spark.databricks.iceberg.commitInfo.userMetadata=overwrite-comment
INSERT OVERWRITE target_table SELECT * FROM data_source
```

### Python

```python
df.write \
  .mode("overwrite") \
  .option("userMetadata", "overwrite-comment") \
  .saveAsTable("target_table")

df.write \
  .mode("append") \
  .option("userMetadata", "append-comment") \
  .saveAsTable("target_table")
```

`userMetadata` works with any write mode, including `overwrite` and `append`.

### Scala

```scala
df.write
  .mode("overwrite")
  .option("userMetadata", "overwrite-comment")
  .saveAsTable("target_table")

df.write
  .mode("append")
  .option("userMetadata", "append-comment")
  .saveAsTable("target_table")
```

`userMetadata` works with any write mode, including `overwrite` and `append`.

## Notes on compute types

On classic compute, you can also specify user-defined commit metadata using the SparkSession configuration keys `spark.databricks.delta.commitInfo.userMetadata` (Delta) or `spark.databricks.iceberg.commitInfo.userMetadata` (Iceberg). If both the DataFrameWriter option `userMetadata` and the SparkSession configuration are specified, the DataFrameWriter option takes precedence.

On serverless compute, use the DataFrameWriter option `userMetadata` directly. The SparkSession configuration keys for commit metadata are not supported on serverless compute.
