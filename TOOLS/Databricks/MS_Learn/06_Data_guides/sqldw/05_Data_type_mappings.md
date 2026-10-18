---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sqldw/05_Data_type_mappings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Microsoft Azure Synapse - Data type mappings

[← Supported pushdowns](<04_Supported_pushdowns.md>) · [overview ↑](<_index.md>) · section 5/5 of [Run federated queries on Microsoft Azure Synapse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Microsoft Azure Synapse (SQL Data Warehouse) data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sqldw); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you read from Synapse / SQL Data Warehouse to Spark, data types map as follows:

| Synapse type | Spark type |
| --- | --- |
| `decimal`, `money`, `numeric`, `smallmoney` | `DecimalType` |
| `smallint` | `ShortType` |
| `tinyint` | `ByteType` |
| `int` | `IntegerType` |
| `bigint` | `LongType` |
| `real` | `FloatType` |
| `float` | `DoubleType` |
| `char`, `nchar`, `ntext`, `nvarchar`, `text`, `uniqueidentifier`, `varchar`, `xml` | `StringType` |
| `binary`, `geography`, `geometry`, `image`, `timestamp`, `udt`, `varbinary` | `BinaryType` |
| `bit` | `BooleanType` |
| `date` | `DateType` |
| `datetime`, `datetime2`, `smalldatetime`, `time` | `TimestampType`/`TimestampNTZType`\* |

\*When you read from Synapse / SQL Data Warehouse (SQLDW), SQLDW `datetimes` are mapped to Spark `TimestampType` if `preferTimestampNTZ = false` (default). SQLDW `datetimes` are mapped to `TimestampNTZType` if `preferTimestampNTZ = true`.
