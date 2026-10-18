---
id: "TOOLS/Databricks/MS_Learn/18_Compute/limitations/07_Hive_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless compute limitations - Hive limitations

[← Caching limitations](<06_Caching_limitations.md>) · [overview ↑](<_index.md>) · section 7/7 of [Serverless compute limitations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about the current limitations of serverless compute for notebooks and jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Hive SerDe tables](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-hiveformat) are not supported. Additionally, the corresponding [LOAD DATA](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-load) command which loads data into a Hive SerDe table is not supported. Using the command will result in an exception.

  Support for data sources is limited to AVRO, BINARYFILE, CSV, DELTA, JSON, KAFKA, ORC, PARQUET, TEXT, and XML.
- [Hive variables](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+VariableSubstitution) (for example `${env:var}`, `${configName}`, `${system:var}`, and `spark.sql.variable`) or config variable references using the `${var}` syntax are not supported. Using Hive variables will result in an exception.

  Instead, use [DECLARE VARIABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-declare-variable), [SET VARIABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-set-variable), and [SQL session variable references](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-variables) and parameter markers ('?', or ':var') to declare, modify, and reference session state. You can also use the [IDENTIFIER clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-names-identifier-clause) to parameterize object names in many cases.

## Supported data sources

Serverless compute supports the following data sources for DML operations (write, update, delete):

- `CSV`
- `JSON`
- `AVRO`
- `DELTA`
- `KAFKA`
- `PARQUET`
- `ORC`
- `TEXT`
- `UNITY_CATALOG`
- `BINARYFILE`
- `XML`
- `SIMPLESCAN`
- `ICEBERG`

Serverless compute supports the following data sources for read operations:

- `CSV`
- `JSON`
- `AVRO`
- `DELTA`
- `KAFKA`
- `PARQUET`
- `ORC`
- `TEXT`
- `UNITY_CATALOG`
- `BINARYFILE`
- `XML`
- `SIMPLESCAN`
- `ICEBERG`
- `MYSQL`
- `POSTGRESQL`
- `SQLSERVER`
- `REDSHIFT`
- `SNOWFLAKE`
- `SQLDW` (Azure Synapse)
- `DATABRICKS`
- `BIGQUERY`
- `ORACLE`
- `SALESFORCE`
- `SALESFORCE_DATA_CLOUD`
- `TERADATA`
- `WORKDAY_RAAS`
- `MONGODB`
