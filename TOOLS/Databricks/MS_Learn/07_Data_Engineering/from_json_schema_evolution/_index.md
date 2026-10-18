---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines

**Learn page, split into 9 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution)

<!-- explainer:start -->
> **From Microsoft Learn** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in Public Preview.

In Lakeflow pipelines, the `from_json` SQL function can infer and evolve the schema of JSON blobs automatically, without you providing an explicit schema.

## Sections (read in order)

1. [How `from_json` works in pipelines](<01_How_from_json_works_in_pipelines.md>)
2. [Syntax: Automatically infer and evolve the schema](<02_Syntax_Automatically_infer_and_evo.md>)
3. [Schema Inference](<03_Schema_Inference.md>)
4. [Override schema inference using schema hints](<04_Override_schema_inference_using_sc.md>)
5. [Evolve the schema using `schemaEvolutionMode`](<05_Evolve_the_schema_using_schemaEvol.md>)
6. [Handle corrupt records](<06_Handle_corrupt_records.md>)
7. [Refer to a field in the from\_json output](<07_Refer_to_a_field_in_the_from_json.md>)
8. [Examples: Automatically infer and evolve the schema](<08_Examples_Automatically_infer_and_e.md>)
9. [FAQs](<09_FAQs.md>)
