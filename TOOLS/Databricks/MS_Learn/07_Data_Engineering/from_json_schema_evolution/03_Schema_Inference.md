---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution/03_Schema_Inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines - Schema Inference

[← Syntax: Automatically infer and evolve the schema](<02_Syntax_Automatically_infer_and_evo.md>) · [Override schema inference using schema hints →](<04_Override_schema_inference_using_sc.md>) · section 3/9 of [Infer and evolve the schema using from_json in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`from_json` infers the schema from the first batch of JSON data columns and internally indexes it by its `schemaLocationKey` (required).

If the JSON string is a single object (for example, `{"id": 123, "name": "John"}`), `from_json` infers a schema of type STRUCT and adds a [`rescuedDataColumn`](#rescue) to the list of fields.

```
STRUCT<id LONG, name STRING, _rescued_data STRING>
```

However, if the JSON string has a top-level array (such as `["id": 123, "name": "John"]`), then `from_json` wraps the ARRAY in a STRUCT. This approach enables rescuing data that is incompatible with the inferred schema. You have the option to [explode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/explode) the array values into separate rows downstream.

```
STRUCT<value ARRAY<id LONG, name STRING>, _rescued_data STRING>
```
