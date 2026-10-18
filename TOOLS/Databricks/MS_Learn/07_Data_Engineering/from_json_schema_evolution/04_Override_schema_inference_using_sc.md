---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution/04_Override_schema_inference_using_sc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines - Override schema inference using schema hints

[← Schema Inference](<03_Schema_Inference.md>) · [Evolve the schema using `schemaEvolutionMode` →](<05_Evolve_the_schema_using_schemaEvol.md>) · section 4/9 of [Infer and evolve the schema using from_json in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can optionally provide `schemaHints` to influence how `from_json` infers the type of a column. This is helpful when you know that a column is of a specific data type, or if you want to choose a more general data type (for example, a double instead of an integer). You can provide an arbitrary number of hints for column data types using SQL schema specification syntax. The semantics for schema hints are the same as for the Auto Loader [schema hints](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#override-schema-inference-with-schema-hints). For example:

```sql
SELECT
-- The JSON `{"a": 1}` will treat `a` as a BIGINT
from_json(data, NULL, map('schemaLocationKey', 'w', 'schemaHints', '')),
-- The JSON `{"a": 1}` will treat `a` as a STRING
from_json(data, NULL, map('schemaLocationKey', 'x', 'schemaHints', 'a STRING')),
-- The JSON `{"a": {"b": 1}}` will treat `a` as a MAP<STRING, BIGINT>
from_json(data, NULL, map('schemaLocationKey', 'y', 'schemaHints', 'a MAP<STRING, BIGINT'>)),
-- The JSON `{"a": {"b": 1}}` will treat `a` as a STRING
from_json(data, NULL, map('schemaLocationKey', 'z', 'schemaHints', 'a STRING')),
FROM STREAM READ_FILES(...)
```

When the JSON string contains a top-level ARRAY, it is wrapped in a STRUCT. In these cases, schema hints are applied to the ARRAY schema instead of the wrapped STRUCT. For example, consider a JSON string with a top-level array such as:

```
[{"id": 123, "name": "John"}]
```

The inferred ARRAY schema is wrapped in a STRUCT:

```
STRUCT<value ARRAY<id LONG, name STRING>, _rescued_data STRING>
```

To change the data type of `id`, specify the schema hint as `element.id` STRING. To add a new column of type DOUBLE, specify `element.new_col` DOUBLE. Because of these hints, the schema for the top-level JSON array becomes:

```
struct<value array<id STRING, name STRING, new_col DOUBLE>, _rescued_data STRING>
```
