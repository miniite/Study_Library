---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution/05_Evolve_the_schema_using_schemaEvol"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines - Evolve the schema using `schemaEvolutionMode`

[← Override schema inference using schema hints](<04_Override_schema_inference_using_sc.md>) · [Handle corrupt records →](<06_Handle_corrupt_records.md>) · section 5/9 of [Infer and evolve the schema using from_json in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`from_json` detects the addition of new columns as it processes your data. When `from_json` detects a new field, it updates the inferred schema with the latest schema by merging new columns to the end of the schema. The data types of existing columns remain unchanged. After the schema update, the pipeline restarts automatically with the updated schema.

`from_json` supports the following modes for schema evolution, which you set using the optional `schemaEvolutionMode` setting. These modes are consistent with [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#how-does-auto-loader-schema-evolution-work).

| `schemaEvolutionMode` | Behavior on reading a new column |
| --- | --- |
| `addNewColumns` (default) | Stream fails. New columns are added to the schema. Existing columns do not evolve data types. |
| `rescue` | Schema is never evolved and stream does not fail due to schema changes. All new columns are recorded in the [rescued data column](#rescue). |
| `failOnNewColumns` | Stream fails. Stream does not restart unless the `schemaHints` are updated or the offending data is removed. |
| `none` | Does not evolve the schema, new columns are ignored, and data is not rescued unless the `rescuedDataColumn` option is set. Stream does not fail due to schema changes. |

For example:

```sql
SELECT
-- If a new column appears, the pipeline will automatically add it to the schema:
from_json(a, NULL, map('schemaLocationKey', 'w', 'schemaEvolutionMode', 'addNewColumns')),
-- If a new column appears, the pipeline will add it to the rescued data column:
from_json(b, NULL, map('schemaLocationKey', 'x', 'schemaEvolutionMode', 'rescue')),
-- If a new column appears, the pipeline will ignore it:
from_json(c, NULL, map('schemaLocationKey', 'y', 'schemaEvolutionMode', 'none')),
-- If a new column appears, the pipeline will fail:
from_json(d, NULL, map('schemaLocationKey', 'z', 'schemaEvolutionMode', 'failOnNewColumns')),
FROM STREAM READ_FILES(...)
```

## Rescued data column

A rescued data column is automatically added to your schema as `_rescued_data`. You can rename the column by setting the `rescuedDataColumn` option. For example:

```
from_json(jsonStr, None, {"schemaLocationKey": "keyX", "rescuedDataColumn": "my_rescued_data"})
```

When you choose to use the rescued data column, any columns that don't match the inferred schema are rescued instead of dropped. This might happen because of a data type mismatch, a missing column in the schema, or a column name casing difference.
