---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/bigquery/07_Supported_pushdowns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Google BigQuery - Supported pushdowns

[← Read BigQuery external tables](<06_Read_BigQuery_external_tables.md>) · [Data type mappings →](<08_Data_type_mappings.md>) · section 7/8 of [Run federated queries on Google BigQuery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to configure Lakehouse Federation to run federated queries on Google BigQuery data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery](https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pushdown support depends on whether materialization is enabled. Some operations push down to BigQuery compute automatically, while others require materialization.

The following pushdowns are supported without materialization:

- Filters, pushed as BigQuery Storage API row restrictions (simple predicates only — column-to-literal comparisons, `IN`, `IS NULL`, `LIKE`, and `AND` or `OR` combinations of these). Filters that reference the operators or functions listed below require materialization.
- Projections

The following additional pushdowns are supported with materialization enabled. With materialization, filters are compiled to SQL instead of BigQuery Storage API row restrictions, so they can additionally contain the following operators and functions:

- Limit
- Offset, when used with limit
- Aggregates
- Sorting, when used with limit
- Joins (Databricks Runtime 16.1 or above)
- Comparison, Boolean, bitwise, and arithmetic operators (arithmetic operators push down only when ANSI mode is enabled)
- Mathematical functions (`ABS`, `FLOOR`) — partial support, filter expressions only
- String functions (`CONCAT`, `UPPER`, `LOWER`, `LENGTH`, `TRIM`, `LTRIM`, `RTRIM`) — partial support, filter expressions only
- `Contains`, `Startswith`, `Endswith`
- Date, time, and timestamp functions (`DATE_TRUNC`, and `EXTRACT` for year, quarter, month, day, hour, and minute) — partial support, filter expressions only
- Miscellaneous functions (`COALESCE`, `Cast`, `CASE WHEN`, `IF`, and array element access) — partial support, filter expressions only

The following pushdowns are not supported:

- Window functions
