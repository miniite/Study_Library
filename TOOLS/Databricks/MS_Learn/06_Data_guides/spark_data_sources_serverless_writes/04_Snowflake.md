---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/spark_data_sources_serverless_writes/04_Snowflake"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources-serverless-writes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless write options for bundled connectors - Snowflake

[← MySQL](<03_MySQL.md>) · [Redshift →](<05_Redshift.md>) · section 4/5 of [Serverless write options for bundled connectors](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Reference of supported write options for bundled Spark connectors on serverless compute in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources-serverless-writes](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources-serverless-writes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections list the supported options for the Snowflake connector, organized by function.

### Connection

The following options configure the connection to Snowflake and control session behavior.

| Option | Description |
| --- | --- |
| `host` | Snowflake account hostname (for example, `<account>.snowflakecomputing.com`). |
| `port` | Port number. Default: `443`. |
| `sfaccount` | Snowflake account identifier. |
| `sfauthenticator` | Authentication method: `snowflake` (password), `oauth` (token), or `snowflake_jwt` (key pair). Default: `snowflake`. |
| `networktimeout` | Timeout in seconds for network operations. |
| `sftimezone` | Timezone for timestamp operations (for example, `America/New_York`). |
| `client_session_keep_alive` | If `true`, sends keepalive signals to prevent session timeout during long-running operations. Default: `false`. |
| `ocspfailopen` | If `true`, allows connections to proceed when OCSP certificate validation is unavailable (fail-open mode). Default: `true`. |

### Authentication

The following options supply credentials for the authentication method configured in `sfauthenticator`. Staging credentials (`temporary_aws_*`, `awsaccesskey`, `temporary_azure_sas_token`) are required when Snowflake stages write data through cloud storage.

| Option | Description |
| --- | --- |
| `sfuser` | Snowflake username. |
| `sfpassword` | Snowflake password. Used when `sfauthenticator` is `snowflake`. |
| `sfToken` | OAuth access token. Used when `sfauthenticator` is `oauth`. |
| `pem_private_key` | Private key in PEM format for key-pair authentication. Used when `sfauthenticator` is `snowflake_jwt`. |
| `temporary_aws_access_key_id` | Temporary AWS access key ID for S3 staging. Preferred over `awsaccesskey` when using short-lived credentials. |
| `temporary_aws_secret_access_key` | Temporary AWS secret access key for S3 staging. |
| `temporary_aws_session_token` | Temporary AWS session token for S3 staging. |
| `temporary_azure_sas_token` | Temporary Azure SAS token for Azure Blob Storage staging. |
| `awsaccesskey` | AWS access key for S3 staging. |
| `awssecretkey` | AWS secret key for S3 staging. |

### Target

The following options specify the Snowflake database, schema, warehouse, and table to write to.

| Option | Description |
| --- | --- |
| `sfdatabase` | Snowflake database name. |
| `sfschema` | Snowflake schema name. |
| `sfwarehouse` | Snowflake virtual warehouse used for query execution. |
| `sfrole` | Snowflake role for the session. |
| `dbtable` | Target table name. |

### Write behavior

The following options control how data is written to the target Snowflake table.

| Option | Description |
| --- | --- |
| `column_mapping` | How DataFrame columns are matched to Snowflake table columns: `name` (by column name) or `position` (by column order). Default: `name`. |
| `column_mismatch_behavior` | Behavior when DataFrame and table columns don't align: `error` or `ignore`. Default: `error`. |
| `truncate_table` | If `true`, truncates the target table before writing. Default: `false`. |
| `usestagingtable` | If `true`, stages data in a temporary table before swapping into the target, enabling atomic writes. Default: `true`. |
| `internal_execute_query_in_sync_mode` | If `true`, executes Snowflake queries synchronously. Default: `false`. |
| `autopushdown` | If `true`, pushes filter and aggregation operations down to Snowflake for execution. Default: `true`. |
