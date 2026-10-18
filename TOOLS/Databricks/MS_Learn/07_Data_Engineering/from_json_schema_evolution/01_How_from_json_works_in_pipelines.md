---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution/01_How_from_json_works_in_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines - How `from_json` works in pipelines

[← overview](<_index.md>) · [Syntax: Automatically infer and evolve the schema →](<02_Syntax_Automatically_infer_and_evo.md>) · section 1/9 of [Infer and evolve the schema using from_json in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `from_json` SQL function parses a JSON string column and returns a struct value. When used outside of a pipeline, you must explicitly provide the schema of the returned value using the `schema` argument. When used in a pipeline, you can enable schema inference and evolution, which automatically manages the schema of the returned value. This feature simplifies both the initial setup (especially when the schema is unknown) and ongoing operations when the schema changes frequently. It processes arbitrary JSON blobs from streaming data sources such as [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/), Kafka, or Kinesis.

Specifically, when used in a pipeline, schema inference and evolution for the `from_json` SQL function can:

- Detect new fields in incoming JSON records (including nested JSON objects)
- Infer the field types and map them to appropriate Spark data types
- Automatically evolve the schema to accommodate new fields
- Automatically handle data that does not conform to the current schema
