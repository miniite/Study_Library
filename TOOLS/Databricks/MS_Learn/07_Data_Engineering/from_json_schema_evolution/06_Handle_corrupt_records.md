---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution/06_Handle_corrupt_records"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines - Handle corrupt records

[← Evolve the schema using `schemaEvolutionMode`](<05_Evolve_the_schema_using_schemaEvol.md>) · [Refer to a field in the from\_json output →](<07_Refer_to_a_field_in_the_from_json.md>) · section 6/9 of [Infer and evolve the schema using from_json in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To store records that are malformed and cannot be parsed, add a `_corrupt_record` column by setting schema hints, like in the following example:

```sql
CREATE STREAMING TABLE bronze AS
  SELECT
    from_json(value, NULL,
      map('schemaLocationKey', 'nycTaxi',
          'schemaHints', '_corrupt_record STRING',
          'columnNameOfCorruptRecord', '_corrupt_record')) jsonCol
  FROM STREAM READ_FILES('/databricks-datasets/nyctaxi/sample/json/', format => 'text')
```

To rename the corrupt record column, set the `columnNameOfCorruptRecord` option.

The JSON parser supports three modes for handling corrupt records:

| Mode | Description |
| --- | --- |
| `PERMISSIVE` | For corrupted records, puts the malformed string into a field configured by `columnNameOfCorruptRecord` and sets malformed fields to `null`. To keep corrupt records, you can set a string type field named `columnNameOfCorruptRecord` in a user-defined schema. If a schema does not have the field, corrupt records are dropped during parsing. When inferring a schema, the parser implicitly adds a `columnNameOfCorruptRecord` field in the output schema. |
| `DROPMALFORMED` | Ignores corrupted records. When you use `DROPMALFORMED` mode with `rescuedDataColumn`, data type mismatches do not cause records to be dropped. Only corrupt records are dropped, such as incomplete or malformed JSON. |
| `FAILFAST` | Throws an exception when the parser meets corrupted records. When you use `FAILFAST` mode with `rescuedDataColumn`, data type mismatches do not throw an error. Only corrupt records throw errors, such as incomplete or malformed JSON. |
