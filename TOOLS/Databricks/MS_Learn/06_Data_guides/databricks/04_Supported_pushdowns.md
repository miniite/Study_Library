---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/databricks/04_Supported_pushdowns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on another Databricks workspace - Supported pushdowns

[← Create a foreign catalog](<03_Create_a_foreign_catalog.md>) · [overview ↑](<_index.md>) · section 4/4 of [Run federated queries on another Databricks workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on data that is in another Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks](https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the pushdown operations supported for Databricks-to-Databricks, along with the compute required for each.

| Pushdown | Supported compute |
| --- | --- |
| Aggregates | Supported All compute |
| Arithmetic operators (such as +, -, \*, %, /) — not supported if [ANSI mode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance) is disabled | Supported All compute |
| Bitwise operators (&, |, ^ and ~) | Supported All compute |
| Boolean operators (such as =, <=>, <, <=, >, >=) | Supported All compute |
| Contains, Startswith, Endswith | Supported All compute |
| Date, Time, and Timestamp parts (EXTRACT DAY, MONTH, YEAR, QUARTER, WEEK, HOUR, MINUTE, SECOND; filter expressions only) | Supported All compute |
| Filters | Supported All compute |
| Limit | Supported All compute |
| Mathematical functions (SIN, COS, ABS, FLOOR; filter expressions only; ABS is not supported if [ANSI mode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance) is disabled) | Supported Databricks Runtime 15.4 and above, and SQL warehouses |
| COALESCE function (partial support, filter expressions only) | Supported Databricks Runtime 15.4 and above, and SQL warehouses |
| Offset | Supported All compute |
| Projections | Supported All compute |
| Sorting, when used with limit | Supported All compute |
| String functions (UPPER, LOWER, CONCAT, TRIM, CHAR\_LENGTH; filter expressions only) | Supported Databricks Runtime 15.4 and above, and SQL warehouses |
| Table samples (TABLESAMPLE BERNOULLI or default sampling, without replacement) | Supported All compute |
| Joins | Not supported Not supported |
| Window functions | Not supported Not supported |

## Data type mappings

Data types typically map one-to-one when you use Databricks-to-Databricks federation. However, the following data types map to `StringType`:

| From | To |
| --- | --- |
| `ArrayType` | `StringType` |
| `IntervalType` | `StringType` |
| `MapType` | `StringType` |
| `StructType` | `StringType` |
