---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/from_json_schema_evolution/09_FAQs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Infer and evolve the schema using from_json in pipelines - FAQs

[← Examples: Automatically infer and evolve the schema](<08_Examples_Automatically_infer_and_e.md>) · [overview ↑](<_index.md>) · section 9/9 of [Infer and evolve the schema using from_json in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - In Lakeflow pipelines, from\_json can infer and evolve JSON schemas automatically, which simplifies setup and handles frequent schema changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/from-json-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section answers frequently asked questions about schema inference and evolution support in the `from_json` function.

### What is the difference between `from_json` and `parse_json`?

The [`parse_json`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/parse_json) function returns a `VARIANT` value from the JSON string.

VARIANT provides a flexible and efficient way to store semi-structured data. This circumvents schema inference and evolution by doing away with strict types altogether. However, if you want to enforce a schema at write time (for example, because you have a relatively strict schema), `from_json` might be a better option.

The following table describes the differences between `from_json` and `parse_json`:

| Function | Use cases | Availability |
| --- | --- | --- |
| `from_json` | Schema evolution with `from_json` maintains the schema. This is helpful when:   - You want to enforce your data schema (for example, reviewing every schema change before persisting it). - You want to optimize storage and require low query latency and cost. - You want to fail on data with mismatched types. - You want to extract partial results from corrupted JSON records and store the malformed record in the `_corrupt_record` column. In contrast, VARIANT ingestion returns an error for invalid JSON. | Available with schema inference & evolution only in pipelines |
| `parse_json` | VARIANT is particularly well-suited to holding data that does not need to be schematized. For example:   - You want to keep the data semi-structured because it's flexible. - The schema changes too quickly to cast it into a schema without frequent stream failures and restarts. - You don't want to fail on data with mismatched types. (VARIANT ingestion always succeeds for valid JSON records, even if there are type mismatches.) - Your users don't want to deal with the rescued data column containing fields that don't conform to the schema. | Available in and outside of pipelines |

### Can I use `from_json` schema inference and evolution syntax outside of pipelines?

No, you can't use `from_json` schema inference and evolution syntax outside of pipelines.

### How do I access the schema inferred by `from_json`?

View the schema of the target streaming table.

### Can I pass `from_json` a schema and also do evolution?

No, you can't pass `from_json` a schema and also do evolution. However, you can provide schema hints to override some or all the fields inferred by `from_json`.

### What happens to the schema if the table is fully refreshed?

The schema locations associated with the table are cleared, and the schema is re-inferred from scratch.
