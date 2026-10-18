---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sql_server/05_Data_type_mappings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Microsoft SQL Server - Data type mappings

[← Supported pushdowns](<04_Supported_pushdowns.md>) · [overview ↑](<_index.md>) · section 5/5 of [Run federated queries on Microsoft SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure Databricks Lakehouse Federation to run federated queries on Microsoft SQL Server data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you read from SQL Server to Spark, data types map as follows:

| SQL Server type | Spark type |
| --- | --- |
| `bigint` (unsigned), `decimal`, `money`, `numeric`, `smallmoney` | `DecimalType` |
| `smallint`, `tinyint` | `ShortType` |
| `int` | `IntegerType` |
| `bigint` (if signed) | `LongType` |
| `real` | `FloatType` |
| `float` | `DoubleType` |
| `char`, `nchar`, `uniqueidentifier` | `CharType` |
| `nvarchar`, `varchar` | `VarcharType` |
| `text`, `xml` | `StringType` |
| `binary`, `geography`, `geometry`, `image`, `timestamp`, `udt`, `varbinary` | `BinaryType` |
| `bit` | `BooleanType` |
| `date` | `DateType` |
| `datetime`, `datetime2`, `smalldatetime`, `time` | `TimestampType`/`TimestampNTZType` |

\*When you read from SQL Server, SQL Server `datetimes` are mapped to Spark `TimestampType` if `preferTimestampNTZ = false` (default). SQL Server `datetimes` are mapped to `TimestampNTZType` if `preferTimestampNTZ = true`.

## Additional resources

- [Join pushdown in Lakehouse Federation](<../performance_recommendations/_index.md>)
- [Networking recommendations for Lakehouse Federation](<../networking.md>)
- [Query external databases using the `remote_query` function](<../remote_queries/_index.md>)
