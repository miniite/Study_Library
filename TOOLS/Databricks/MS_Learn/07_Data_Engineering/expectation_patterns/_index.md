---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/expectation_patterns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expectation recommendations and advanced patterns

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns)

<!-- explainer:start -->
> **From Microsoft Learn** - Advanced expectation patterns in Lakeflow pipelines: reusable rules, row count and primary key checks, schema evolution, and quarantining invalid records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Advanced expectation patterns combine expectations across multiple datasets to enforce data quality at scale. These patterns assume you understand the syntax and semantics of materialized views, streaming tables, and expectations.

For a basic overview of expectations behavior and syntax, see [Manage data quality with pipeline expectations](<../expectations/_index.md>).

## Sections (read in order)

1. [Portable and reusable expectations](<01_Portable_and_reusable_expectations.md>)
2. [Validation tables and pipeline control flow](<02_Validation_tables_and_pipeline_con.md>)
3. [Row count validation](<03_Row_count_validation.md>)
4. [Missing record detection](<04_Missing_record_detection.md>)
5. [Schema evolution pattern](<05_Schema_evolution_pattern.md>)
6. [Range-based validation pattern](<06_Range_based_validation_pattern.md>)
7. [Quarantine invalid records](<07_Quarantine_invalid_records.md>)
