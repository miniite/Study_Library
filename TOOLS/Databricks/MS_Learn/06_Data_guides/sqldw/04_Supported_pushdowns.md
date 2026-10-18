---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sqldw/04_Supported_pushdowns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Microsoft Azure Synapse - Supported pushdowns

[← Create a foreign catalog](<03_Create_a_foreign_catalog.md>) · [Data type mappings →](<05_Data_type_mappings.md>) · section 4/5 of [Run federated queries on Microsoft Azure Synapse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Microsoft Azure Synapse (SQL Data Warehouse) data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the pushdown operations supported for Azure Synapse (SQL Data Warehouse), along with the compute required for each.

| Pushdown | Supported compute |
| --- | --- |
| Filters | Supported All compute |
| Contains, Startswith, Endswith | Supported All compute |
| Limit | Supported All compute |
| Mathematical functions SIN, COS, FLOOR, ABS (when ANSI is enabled) — partial support, filter expressions only | Supported All compute |
| Miscellaneous functions Cast — partial support, filter expressions only | Supported All compute |
| Projections | Supported All compute |
| String functions (UPPER, LOWER, CONCAT, TRIM — partial support, filter expressions only) | Supported All compute |
| Aggregates (Average, Count, Max, Min, StddevPop, StddevSamp, Sum, VariancePop, VarianceSamp) | Supported All compute |
| Arithmetic operators (such as +, -, \*, %, /) — not supported if ANSI is disabled | Supported All compute |
| Boolean operators (such as =, <=>, <, <=, >, >=) | Supported All compute |
| Bitwise operators (&, |, ^ and ~) | Supported All compute |
| Sorting, when used with limit | Supported All compute |
| Joins | Not supported Not supported |
| Window functions | Not supported Not supported |
