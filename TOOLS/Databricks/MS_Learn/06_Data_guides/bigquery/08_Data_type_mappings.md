---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/bigquery/08_Data_type_mappings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Google BigQuery - Data type mappings

[← Supported pushdowns](<07_Supported_pushdowns.md>) · [overview ↑](<_index.md>) · section 8/8 of [Run federated queries on Google BigQuery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to configure Lakehouse Federation to run federated queries on Google BigQuery data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery](https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows the BigQuery to Spark data type mapping.

| BigQuery type | Spark type |
| --- | --- |
| `BIGNUMERIC`, `NUMERIC` | `DecimalType`\* |
| `INT64` | `LongType` |
| `FLOAT64` | `DoubleType` |
| `ARRAY`, `GEOGRAPHY`, `JSON`, `STRING`, `STRUCT` | `VarcharType` |
| `BYTES` | `BinaryType` |
| `BOOL` | `BooleanType` |
| `DATE` | `DateType` |
| `DATETIME` | `TimestampNTZType`, except `StringType` in Databricks Runtime 16.4 through 17.x\*\* |
| `TIME`, `TIMESTAMP` | `TimestampType`/`TimestampNTZType` |
| Any type with `REPEATED` mode | `ArrayType` of the corresponding Spark type\*\*\* |

\* BigQuery `BIGNUMERIC` has a precision of up to 76 digits, which exceeds Spark's maximum `DecimalType` precision of 38. By default, `BIGNUMERIC` maps to `DecimalType(38, 38)`. To configure the scale, use the `bigNumericDefaultScale` catalog option. Allowed values are [`0`, `38`]. For example, `bigNumericDefaultScale = '10'` maps `BIGNUMERIC` to `DecimalType(38, 10)`. BigQuery `NUMERIC` maps to its declared precision and scale.

\*\* The connector started using the BigQuery Storage API in Databricks Runtime 16.4. From Databricks Runtime 16.4 through 17.x, the Storage API mapped BigQuery `DATETIME` to Spark `StringType` instead of `TimestampNTZType`. Databricks Runtime 18.0 restores the `TimestampNTZType` mapping.

\*\*\* In BigQuery, a column with `REPEATED` mode maps to a Spark `ArrayType` containing the corresponding Spark type. For example, a BigQuery `REPEATED STRING` column maps to `ArrayType(VarcharType)`, and a BigQuery `REPEATED INT64` column maps to `ArrayType(LongType)`.

When you read from BigQuery, BigQuery `Timestamp` is mapped to Spark `TimestampType` if `preferTimestampNTZ = false` (default). BigQuery `Timestamp` is mapped to `TimestampNTZType` if `preferTimestampNTZ = true`.

Note

BigQuery `INTERVAL` columns are not currently supported. A foreign table that contains an `INTERVAL` column fails when its schema loads, so you can't describe, query, or ingest the table. Tables without an `INTERVAL` column are unaffected.

## Troubleshooting

The following section describes a common error and its resolution when using the BigQuery connector.

### `Error creating destination table using the following query [<query>]`

Common cause: The service account used by the connection does not have the **BigQuery User** role.

Resolution:

1. Grant the **BigQuery User** role to the service account used by the connection. This role is required to create the materialization dataset that temporarily stores query results.
2. Re-run the query.
