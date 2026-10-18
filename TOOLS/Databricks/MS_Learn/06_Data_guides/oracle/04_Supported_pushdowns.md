---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/oracle/04_Supported_pushdowns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Oracle - Supported pushdowns

[← Create a foreign catalog](<03_Create_a_foreign_catalog.md>) · [Troubleshooting →](<05_Troubleshooting.md>) · section 4/5 of [Run federated queries on Oracle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Oracle data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle](https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the pushdown operations supported for Oracle, along with the compute required for each.

| Pushdown | Supported compute |
| --- | --- |
| Aggregates | Supported All compute |
| Arithmetic operators (such as +, -, \*, %, /) — not supported if ANSI is disabled | Supported All compute |
| Boolean operators (such as =, <=>, <, <=, >, >=) | Supported All compute |
| Contains, Startswith, Endswith | Supported All compute |
| Filters | Supported All compute |
| Limit | Supported All compute |
| Mathematical functions (ABS, FLOOR — partial support, filter expressions only) | Supported All compute |
| Miscellaneous functions (such as Alias, Cast, SortOrder — partial support, filter expressions only) | Supported All compute |
| Offset | Supported All compute |
| Projections | Supported All compute |
| Sorting, when used with limit | Supported All compute |
| String functions (UPPER, LOWER, CHAR\_LENGTH, TRIM, RTRIM, LTRIM, CONCAT, RPAD, LPAD — partial support, filter expressions only) | Supported All compute |
| Joins | Supported Databricks Runtime 17.2 and above and SQL warehouse compute. This pushdown is in [Public Preview](<../performance_recommendations/_index.md>); enable the **Join Pushdown for Federated Queries** toggle on the **Previews** page. |
| Window functions | Not supported Not supported |

## Data type mappings

When you read from Oracle to Spark, data types map as follows:

| Oracle type | Spark type |
| --- | --- |
| `TIMESTAMP WITH TIMEZONE`, `TIMESTAMP WITH LOCAL TIMEZONE` | `TimestampType` |
| `DATE`, `TIMESTAMP` | `TimestampType`/`TimestampNTZType`\* |
| `NUMBER`, `FLOAT` | `DecimalType`\*\* |
| `BINARY FLOAT` | `FloatType` |
| `BINARY DOUBLE` | `DoubleType` |
| `CHAR`, `NCHAR`, `VARCHAR2`, `NVARCHAR2` | `StringType` |

\* `DATE` and `TIMESTAMP` are mapped to Spark `TimestampType` if `spark.sql.timestampType = TIMESTAMP_LTZ` (default). They are mapped to `TimestampNTZType` if `spark.sql.timestampType = TIMESTAMP_NTZ`.

\*\* `NUMBER` without specifying precision will be mapped to `DecimalType(38, 10)` because there is no support for a pure floating point Decimal in Spark.
