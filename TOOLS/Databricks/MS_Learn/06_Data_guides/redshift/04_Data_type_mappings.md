---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/redshift/04_Data_type_mappings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/redshift"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Amazon Redshift - Data type mappings

[← Create a foreign catalog](<03_Create_a_foreign_catalog.md>) · [overview ↑](<_index.md>) · section 4/4 of [Run federated queries on Amazon Redshift](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Amazon Redshift data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/redshift](https://learn.microsoft.com/en-us/azure/databricks/query-federation/redshift); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you read from Redshift to Spark, data types map as follows:

| Redshift type | Spark type |
| --- | --- |
| `numeric` | `DecimalType` |
| `int2`, `int4` | `IntegerType` |
| `int8`, `oid`, `xid` | `LongType` |
| `float4` | `FloatType` |
| `double precision`, `float8`, `money` | `DoubleType` |
| `bpchar`, `char`, `character varying`, `name`, `super`, `text`, `tid`, `varchar` | `StringType` |
| `bytea`, `geometry`, `varbyte` | `BinaryType` |
| `bit`, `bool` | `BooleanType` |
| `date` | `DateType` |
| `tabstime`, `time`, `time` with time zone, `timetz`, `time` without time zone, `timestamp` with time zone, `timestamp`, `timestamptz`, `timestamp` without time zone\* | `TimestampType`/`TimestampNTZType` |

\*When you read from Redshift, Redshift `Timestamp` is mapped to Spark `TimestampType` if `infer_timestamp_ntz_type = false` (default). Redshift `Timestamp` is mapped to `TimestampNTZType` if `infer_timestamp_ntz_type = true`.

## Limitations

- You cannot run federated queries on Amazon Redshift external data.
