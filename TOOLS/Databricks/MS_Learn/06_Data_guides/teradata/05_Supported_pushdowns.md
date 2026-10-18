---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/teradata/05_Supported_pushdowns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Teradata - Supported pushdowns

[← ANSI compliance](<04_ANSI_compliance.md>) · [overview ↑](<_index.md>) · section 5/5 of [Run federated queries on Teradata](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Teradata data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata](https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the pushdown operations supported for Teradata, along with the compute required for each.

| Pushdown | Supported compute |
| --- | --- |
| Aggregates | Supported All compute |
| Arithmetic operators (such as +, -, \*, %, /) — not supported if [ANSI mode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance) is disabled | Supported All compute |
| Bitwise operators (&, |, ^) | Supported All compute |
| Boolean operators (such as =, <=>, <, <=, >, >=) | Supported All compute |
| Contains, Startswith, Endswith, Like | Supported All compute |
| Filters | Supported All compute |
| Limit | Supported All compute |
| Mathematical functions (FLOOR, CEIL, ROUND, ABS, MOD, POWER, SQRT, LN, EXP, LEAST, GREATEST, COS, COSH, ACOS, SIN, SINH, ASIN, TAN, TANH, ATAN — partial support, filter expressions only; ABS and MOD require [ANSI mode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance)) | Supported All compute |
| Miscellaneous functions (Cast — partial support, filter expressions only) | Supported All compute |
| Projections | Supported All compute |
| Sorting, when used with limit | Supported All compute |
| String functions (UPPER, LOWER, CONCAT, SUBSTRING — partial support, filter expressions only) | Supported All compute |
| String functions (TRIM, LTRIM, RTRIM — partial support, filter expressions only) | Supported Databricks Runtime 17.3 and above and SQL warehouse compute |
| String functions (RPAD — partial support, filter expressions only) | Supported Databricks Runtime 18.1 and above and SQL warehouse compute |
| Joins | Supported Databricks Runtime 17.2 and above and SQL warehouse compute. This pushdown is in [Public Preview](<../performance_recommendations/_index.md>); enable the **Join Pushdown for Federated Queries** toggle on the **Previews** page. |
| Window functions | Not supported Not supported |

## Data type mappings

When you read from Teradata to Spark, data types map as follows:

| Teradata type | Spark type |
| --- | --- |
| `Byte`, `Blob` | `BinaryType` |
| `Byteint`, `Smallint`, `Integer` | `IntegerType` |
| `BigInt` | `LongType` |
| `Float`, `Double`, `Double Precision` | `DoubleType` |
| `Number(n, m)` | `DecimalType` |
| `Number(*, m)`, `Number(*)`, `Number` | Unsupported |
| `Varchar(N)` | `StringType` |
| `Time`, `Timestamp` | `TimestampType` |

## Additional resources

- [Join pushdown in Lakehouse Federation](<../performance_recommendations/_index.md>)
- [Networking recommendations for Lakehouse Federation](<../networking.md>)
- [Query external databases using the `remote_query` function](<../remote_queries/_index.md>)
