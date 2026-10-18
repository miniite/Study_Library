---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution/02_Syntax_Automatically_infer_and_evo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines - Syntax: Automatically infer and evolve the schema

[← How `from_json` works in pipelines](<01_How_from_json_works_in_pipelines.md>) · [Schema Inference →](<03_Schema_Inference.md>) · section 2/9 of [Infer and evolve the schema using from_json in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable schema inference with `from_json` in a pipeline, set the schema to NULL and specify the `schemaLocationKey` option. This enables it to infer and keep track of the schema.

### SQL

```sql
from_json(jsonStr, NULL, map("schemaLocationKey", "<uniqueKey>” [, otherOptions]))
```

### Python

```python
from_json(jsonStr, None, {"schemaLocationKey": "<uniqueKey>”[, otherOptions]})
```

A query can have multiple `from_json` expressions, but each expression must have a unique `schemaLocationKey`. The `schemaLocationKey` must also be unique per pipeline.

### SQL

```sql
SELECT
  value,
  from_json(value, NULL, map('schemaLocationKey', 'keyX')) parsedX,
  from_json(value, NULL, map('schemaLocationKey', 'keyY')) parsedY
FROM STREAM READ_FILES('/databricks-datasets/nyctaxi/sample/json/', format => 'text')
```

### Python

```python
(spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "text")
    .load("/databricks-datasets/nyctaxi/sample/json/")
    .select(
      col("value"),
      from_json(col("value"), None, {"schemaLocationKey": "keyX"}).alias("parsedX"),
      from_json(col("value"), None, {"schemaLocationKey": "keyY"}).alias("parsedY"))
)
```

## Syntax: Fixed schema

If you want to enforce a particular schema instead, you can use the following `from_json` syntax to parse JSON string using that schema:

```
from_json(jsonStr, schema, [, options])
```

This syntax can be used in any Azure Databricks environment, including pipelines. More information is available [here](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_json).
