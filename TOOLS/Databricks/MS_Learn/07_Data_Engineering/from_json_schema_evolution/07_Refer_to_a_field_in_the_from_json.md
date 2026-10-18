---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution/07_Refer_to_a_field_in_the_from_json"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines - Refer to a field in the from\_json output

[← Handle corrupt records](<06_Handle_corrupt_records.md>) · [Examples: Automatically infer and evolve the schema →](<08_Examples_Automatically_infer_and_e.md>) · section 7/9 of [Infer and evolve the schema using from_json in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`from_json` infers the schema during pipeline execution. If a downstream query refers to a `from_json` field before the `from_json` function has executed successfully at least one time, the field doesn't resolve and the query is skipped. In the following example, analysis for the silver table query will be skipped until the `from_json` function in the bronze query has executed and inferred the schema.

```sql
CREATE STREAMING TABLE bronze AS
  SELECT
    from_json(value, NULL, map('schemaLocationKey', 'nycTaxi')) jsonCol
  FROM STREAM READ_FILES('/databricks-datasets/nyctaxi/sample/json/', format => 'text')

CREATE STREAMING TABLE silver AS
  SELECT jsonCol.VendorID, jsonCol.total_amount
  FROM bronze
```

If the `from_json` function and the fields it infers are referred to in the same query, analysis might fail like in the following example:

```sql
CREATE STREAMING TABLE bronze AS
  SELECT
    from_json(value, NULL, map('schemaLocationKey', 'nycTaxi')) jsonCol
  FROM STREAM READ_FILES('/databricks-datasets/nyctaxi/sample/json/', format => 'text')
  WHERE jsonCol.total_amount > 100.0
```

You can fix this by moving the reference to the `from_json` field into a downstream query (like the bronze/silver example above.) Alternatively, you can specify `schemaHints` that contain the referred `from_json` fields. For example:

```sql
CREATE STREAMING TABLE bronze AS
  SELECT
    from_json(value, NULL, map('schemaLocationKey', 'nycTaxi', 'schemaHints', 'total_amount DOUBLE')) jsonCol
  FROM STREAM READ_FILES('/databricks-datasets/nyctaxi/sample/json/', format => 'text')
  WHERE jsonCol.total_amount > 100.0
```
