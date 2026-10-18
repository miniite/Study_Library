---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/postgresql/05_Data_type_mappings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/postgresql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on PostgreSQL - Data type mappings

[← Supported pushdowns](<04_Supported_pushdowns.md>) · [overview ↑](<_index.md>) · section 5/5 of [Run federated queries on PostgreSQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on PostgreSQL data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/postgresql](https://learn.microsoft.com/en-us/azure/databricks/query-federation/postgresql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you read from PostgreSQL to Spark, data types map as follows:

| PostgreSQL type | Spark type |
| --- | --- |
| `numeric` | `DecimalType` |
| `int2` | `ShortType` |
| `int4` (if not signed) | `IntegerType` |
| `int8`, `oid`, `xid`, `int4` (if signed) | `LongType` |
| `float4` | `FloatType` |
| `double precision`, `float8` | `DoubleType` |
| `char` | `CharType` |
| `name`, `varchar`, `tid` | `VarcharType` |
| `bpchar`, `character varying`, `json`, `jsonb`, `money`, `point`, `super`, `text` | `StringType` |
| `bytea`, `geometry`, `varbyte` | `BinaryType` |
| `bit`, `bool` | `BooleanType` |
| `date` | `DateType` |
| `tabstime`, `time`, `time` with time zone, `timetz`, `time` without time zone, `timestamp` with time zone, `timestamp`, `timestamptz`, `timestamp` without time zone\* | `TimestampType`/`TimestampNTZType` |
| Postgresql array type\*\* | `ArrayType` |

\*When you read from Postgresql, Postgresql `Timestamp` is mapped to Spark `TimestampType` if `preferTimestampNTZ = false` (default). Postgresql `Timestamp` is mapped to `TimestampNTZType` if `preferTimestampNTZ = true`.

\*\*Limited array types are supported.

## Additional resources

- [Join pushdown in Lakehouse Federation](<../performance_recommendations/_index.md>)
- [Networking recommendations for Lakehouse Federation](<../networking.md>)
- [Query external databases using the `remote_query` function](<../remote_queries/_index.md>)
