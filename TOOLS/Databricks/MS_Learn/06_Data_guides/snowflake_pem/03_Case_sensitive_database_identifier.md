---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_pem/03_Case_sensitive_database_identifier"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-pem"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (PEM private key) - Case-sensitive database identifiers

[← Create a connection](<02_Create_a_connection.md>) · [overview ↑](<_index.md>) · section 3/3 of [Run federated queries on Snowflake (PEM private key)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Snowflake data that is not managed by Azure Databricks. Authenticate using a PEM private key.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-pem](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-pem); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `database` field of the foreign catalog maps to a Snowflake database identifier. If the Snowflake database identifier is not case-sensitive, the casing you use in the foreign catalog `<database-name>` is preserved. However, if the Snowflake database identifier is case-sensitive, you must wrap the foreign catalog `<database-name>` in double quotes to preserve the case.

For example:

- `database` is converted to `DATABASE`
- `"database"` is converted to `database`
- `"database"""` is converted to `database"`

  To escape a double quote, use another double quote.
- `"database""` results in an error because the double quote is not escaped correctly.

For more information, see [Identifier requirements](https://docs.snowflake.com/sql-reference/identifiers-syntax) in the Snowflake documentation.

## Supported pushdowns

The following pushdowns are supported:

- Filters
- Projections
- Limit
- Offset
- Joins
- Aggregates (Average, Corr, CovPopulation, CovSample, Count, Max, Min, StddevPop, StddevSamp, Sum, VariancePop, VarianceSamp)
- Functions (String functions, Mathematical functions, Date, Time and Timestamp functions, and other miscellaneous functions, such as Alias, Cast, SortOrder)
- Window functions (DenseRank, Rank, RowNumber)
- Sorting
- Top-N (combining sort and limit into a single operation), supported in Databricks Runtime 17.3 and above

## Data type mappings

When you read from Snowflake to Spark, data types map as follows:

| Snowflake type | Spark type |
| --- | --- |
| `decimal`, `number`, `numeric` | `DecimalType` |
| `bigint`, `byteint`, `int`, `integer`, `smallint`, `tinyint` | `IntegerType` |
| `float`, `float4`, `float8` | `FloatType` |
| `double`, `double precision`, `real` | `DoubleType` |
| `char`, `character`, `string`, `text`, `time`, `varchar` | `StringType` |
| `binary` | `BinaryType` |
| `boolean` | `BooleanType` |
| `date` | `DateType` |
| `datetime`, `timestamp`, `timestamp_ltz`, `timestamp_ntz`, `timestamp_tz` | `TimestampType` |

## Limitations

- The Snowflake JDBC driver does not support authentication with encrypted private keys. To avoid errors, generate a key with `-nocrypt` option added, as follows:

  ```bash
  openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -out rsa_key.p8 -nocrypt
  ```

## Additional resources

- [Snowflake: Key-pair authentication and key-pair rotation](https://docs.snowflake.com/en/user-guide/key-pair-auth) in the Snowflake documentation
