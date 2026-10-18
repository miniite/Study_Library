---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/salesforce_data_cloud/05_Supported_pushdowns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Salesforce Data 360 - Supported pushdowns

[← Create a foreign catalog](<04_Create_a_foreign_catalog.md>) · [overview ↑](<_index.md>) · section 5/5 of [Run federated queries on Salesforce Data 360](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Salesforce Data 360 data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud](https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the pushdown operations supported for Salesforce Data 360, along with the compute required for each.

| Pushdown | Supported compute |
| --- | --- |
| Aggregates | Supported All compute |
| Arithmetic operators (such as +, -, \*, %, /) — not supported if [ANSI mode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance) is disabled | Supported All compute |
| Boolean operators (such as =, <=>, <, <=, >, >=) | Supported All compute |
| Contains, Startswith, Endswith | Supported All compute |
| Filters | Supported All compute |
| Limit | Supported All compute |
| Mathematical functions (SIN, COS — partial support, filter expressions only) | Supported All compute |
| Miscellaneous functions (Cast — partial support, filter expressions only) | Supported All compute |
| Offset | Supported All compute |
| Projections | Supported All compute |
| Sorting, when used with limit | Supported All compute |
| Joins | Not supported Not supported |
| Window functions | Not supported Not supported |

## Data type mappings

When you read from Salesforce Data 360 to Spark, data types map as follows:

| Salesforce Data 360 type | Spark type |
| --- | --- |
| `Boolean` | `BooleanType` |
| `Date` | `DateType` |
| `Datetime` | `TimestampType` |
| `Email`, `Phone`, `Text`, `Url` | `StringType` |
| `Number`, `Percent` | `DecimalType(38, 18)` |

## Limitations

- Only one Salesforce data space per Databricks catalog is supported.
- In Databricks Runtime 16.1 and older, case-sensitive table and schema names are not supported. This includes names that have upper case letters on Salesforce Data 360. For example, `MyTable` is not supported.
