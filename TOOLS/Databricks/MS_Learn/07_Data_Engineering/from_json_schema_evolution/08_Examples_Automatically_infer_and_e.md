---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution/08_Examples_Automatically_infer_and_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines - Examples: Automatically infer and evolve the schema

[← Refer to a field in the from\_json output](<07_Refer_to_a_field_in_the_from_json.md>) · [FAQs →](<09_FAQs.md>) · section 8/9 of [Infer and evolve the schema using from_json in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides example code for enabling automatic schema inference and evolution using `from_json` in pipelines.

### Create a streaming table from cloud object storage

The following example uses `read_files` syntax to create a streaming table from cloud object storage.

#### SQL

```sql
CREATE STREAMING TABLE bronze AS
  SELECT
    from_json(value, NULL, map('schemaLocationKey', 'nycTaxi')) jsonCol
  FROM STREAM READ_FILES('/databricks-datasets/nyctaxi/sample/json/', format => 'text')
```

#### Python

```python
@dp.table(comment="from_json autoloader example")
def bronze():
  return (
    spark.readStream
         .format("cloudFiles")
         .option("cloudFiles.format", "text")
         .load("/databricks-datasets/nyctaxi/sample/json/")
         .select(from_json(col("value"), None, {"schemaLocationKey": "nycTaxi"}).alias("jsonCol"))
)
```

### Create a streaming table from Kafka

The following example uses `read_kafka` syntax to create a streaming table from Kafka.

#### SQL

```sql
CREATE STREAMING TABLE bronze AS
  SELECT
    value,
    from_json(value, NULL, map('schemaLocationKey', 'keyX')) jsonCol,
  FROM READ_KAFKA(
    bootstrapSevers => '<server:ip>',
    subscribe => 'events',
    "startingOffsets", "latest"
)
```

#### Python

```python
@dp.table(comment="from_json kafka example")
def bronze():
  return (
    spark.readStream
         .format("kafka")
         .option("kafka.bootstrap.servers", "<server:ip>")
         .option("subscribe", "<topic>")
         .option("startingOffsets", "latest")
         .load()
         .select(col(“value”), from_json(col(“value”), None, {"schemaLocationKey": "keyX"}).alias("jsonCol"))
)
```

## Examples: Fixed schema

For example code using `from_json` with a fixed schema, see [`from_json` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_json).
