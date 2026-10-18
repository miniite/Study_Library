---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/mysql/05_Data_type_mappings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/mysql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on MySQL - Data type mappings

[← Supported pushdowns](<04_Supported_pushdowns.md>) · [overview ↑](<_index.md>) · section 5/5 of [Run federated queries on MySQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on MySQL data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/mysql](https://learn.microsoft.com/en-us/azure/databricks/query-federation/mysql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you read from MySQL to Spark, data types map as follows:

| MySQL type | Spark type |
| --- | --- |
| `bigint` (if not signed), `decimal` | `DecimalType` |
| `int`, `integer`, `mediumint`, `smallint` | `IntegerType` |
| `tinyint(1)` | `BooleanType`/`ByteType`\* |
| `tinyint(>1)` | `ByteType` |
| `bigint` (if signed) | `LongType` |
| `float` | `FloatType` |
| `double` | `DoubleType` |
| `char`, `enum`, `set` | `CharType` |
| `varchar` | `VarcharType` |
| `json`, `longtext`, `mediumtext`, `text`, `tinytext` | `StringType` |
| `binary`, `blob`, `varbinary`, `varchar binary` | `BinaryType` |
| `bit`, `boolean` | `BooleanType` |
| `date`, `year` | `DateType` |
| `datetime`, `time`, `timestamp`\*\* | `TimestampType`/`TimestampNTZType` |

\* MySQL `tinyint(1) signed/unsigned` is mapped to Spark `BooleanType` if catalog option `tinyInt1isBit = true` (default). If catalog option `tinyInt1isBit = false` it is mapped to `ByteType`.

\*\* When you read from MySQL, MySQL `Timestamp` is mapped to Spark `TimestampType` if `preferTimestampNTZ = false` (default). MySQL `Timestamp` is mapped to `TimestampNTZType` if `preferTimestampNTZ = true`.

## Additional resources

- [Join pushdown in Lakehouse Federation](<../performance_recommendations/_index.md>)
- [Networking recommendations for Lakehouse Federation](<../networking.md>)
- [Query external databases using the `remote_query` function](<../remote_queries/_index.md>)
