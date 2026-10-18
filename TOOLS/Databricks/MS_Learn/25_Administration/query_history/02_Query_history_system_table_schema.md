---
id: "TOOLS/Databricks/MS_Learn/25_Administration/query_history/02_Query_history_system_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query history system table reference - Query history system table schema

[← Record availability](<01_Record_availability.md>) · [Query history system table schema - Access masked statement text →](<03_Query_history_system_table_schema.md>) · section 2/8 of [Query history system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - A reference guide for using the query history system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The query history table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | ID of the account. | `11e22ba4-87b9-4cc2` `-9770-d10b894b7118` |
| `workspace_id` | string | The ID of the workspace where the query was run. | `1234567890123456` |
| `statement_id` | string | The ID that uniquely identifies the execution of the statement. You can use this ID to find the statement execution in the **Query History** UI. | `7a99b43c-b46c-432b` `-b0a7-814217701909` |
| `session_id` | string | The Spark session ID. | `01234567-cr06-a2mp` `-t0nd-a14ecfb5a9c2` |
| `execution_status` | string | The statement termination state. Possible values are:   - `FINISHED`: execution was successful - `FAILED`: execution failed with the reason for failure described in the accompanying error message - `CANCELED`: execution was canceled | `FINISHED` |
| `compute` | struct | A struct that represents the type of compute resource used to run the statement and the ID of the resource where applicable. The `type` value is one of:   - `WAREHOUSE`: run on a SQL warehouse. - `SERVERLESS_COMPUTE`: run on serverless compute, such as notebooks, jobs, or [serverless Lakeflow pipelines](<../../07_Data_Engineering/serverless.md>). - `CLASSIC_COMPUTE`: run on classic compute, such as [classic Lakeflow pipelines](<../../07_Data_Engineering/configure_compute.md>). The `warehouse_id` field is only populated when `type` is `WAREHOUSE`. The `cluster_id` field is never populated. | `{` `type: WAREHOUSE,` `cluster_id: NULL,` `warehouse_id: ec58ee3772e8d305` `}` |
| `executed_by_user_id` | string | The ID of the user who ran the statement. | `2967555311742259` |
| `executed_by` | string | The email address or username of the user who ran the statement. | `example@databricks.com` |
| `statement_text` | string | Text of the SQL statement. By default, this field returns `<REDACTED>` unless you are an account admin or a member of the `databricks_pii_access` account-level group. See [Access masked statement text](#statement-text-masking). If you have configured customer-managed keys, see [Reading encrypted fields](#cmk). Due to storage limitations, longer statement text values are compressed. Even with compression, you may reach a character limit. | `SELECT 1` |
| `statement_type` | string | The statement type. For example: `ALTER`, `COPY`, and `INSERT`. | `SELECT` |
| `error_message` | string | Message describing the error condition. If you have configured customer-managed keys, see [Reading encrypted fields](#cmk). | `[INSUFFICIENT_PERMISSIONS]`  `Insufficient privileges:`  `User does not have`  `permission SELECT on table`  `'default.nyctaxi_trips'.` |
| `client_application` | string | Client application that ran the statement. For example: Databricks SQL Editor, Tableau, and Power BI. This field is derived from information provided by client applications. While values are expected to remain static over time, this cannot be guaranteed. | `Databricks SQL Editor` |
| `client_driver` | string | The connector used to connect to Databricks to run the statement. For example: Databricks SQL Driver for Go, Databricks ODBC Driver, Databricks JDBC Driver. | `Databricks JDBC Driver` |
| `cache_origin_statement_id` | string | For query results fetched from cache, this field contains the statement ID of the query that originally inserted the result into the cache. If the query result is not fetched from cache, this field contains the query's own statement ID. | `01f034de-5e17-162d` `-a176-1f319b12707b` |
| `total_duration_ms` | bigint | Total execution time of the statement in milliseconds (excluding result fetch time). | `1` |
| `waiting_for_compute_duration_ms` | bigint | Time spent waiting for compute resources to be provisioned in milliseconds. | `1` |
| `waiting_at_capacity_duration_ms` | bigint | Time spent waiting in queue for available compute capacity in milliseconds. | `1` |
| `execution_duration_ms` | bigint | Time spent executing the statement in milliseconds. | `1` |
| `compilation_duration_ms` | bigint | Time spent loading metadata and optimizing the statement in milliseconds. | `1` |
| `total_task_duration_ms` | bigint | The sum of all task durations in milliseconds. This time represents the combined time it took to run the query across all cores of all nodes. It can be significantly longer than the wall-clock duration if multiple tasks are executed in parallel. It can be shorter than the wall-clock duration if tasks wait for available nodes. | `1` |
| `result_fetch_duration_ms` | bigint | Time spent, in milliseconds, fetching the statement results after the execution finished. | `1` |
| `start_time` | timestamp | The time when Databricks received the request. Timezone information is recorded at the end of the value with `+00:00` representing UTC. | `2022-12-05T00:00:00.000+0000` |
| `end_time` | timestamp | The time the statement execution ended, excluding result fetch time. Timezone information is recorded at the end of the value with `+00:00` representing UTC. | `2022-12-05T00:00:00.000+00:00` |
| `update_time` | timestamp | The time the statement last received a progress update. Timezone information is recorded at the end of the value with `+00:00` representing UTC. | `2022-12-05T00:00:00.000+00:00` |
| `read_partitions` | bigint | The number of partitions read after pruning. | `1` |
| `pruned_files` | bigint | The number of pruned files. | `1` |
| `read_files` | bigint | The number of files read after pruning. | `1` |
| `read_rows` | bigint | Total number of rows read by the statement. | `1` |
| `produced_rows` | bigint | Total number of rows returned by the statement. | `1` |
| `read_bytes` | bigint | Total size of data read by the statement in bytes. | `1` |
| `pruned_files_bytes` | bigint | The number of bytes of files pruned after table partition and file pruning. | `1` |
| `read_files_bytes` | bigint | The number of bytes of files read after table partition and file pruning. | `1` |
| `read_io_cache_percent` | int | The percentage of bytes of persistent data read from the IO cache. | `50` |
| `from_result_cache` | boolean | `TRUE` indicates that the statement result was fetched from the cache. | `TRUE` |
| `spilled_local_bytes` | bigint | Size of data, in bytes, temporarily written to disk while executing the statement. | `1` |
| `written_bytes` | bigint | The size in bytes of persistent data written to cloud object storage. | `1` |
| `written_rows` | bigint | The number of rows of persistent data written to cloud object storage. | `1` |
| `written_files` | bigint | Number of files of persistent data written to cloud object storage. | `1` |
| `shuffle_read_bytes` | bigint | The total amount of data in bytes sent over the network. | `1` |
| `query_source` | struct | A struct that contains key-value pairs representing Databricks entities that were involved in the execution of this statement, such as jobs, notebooks, or dashboards. This field only records Databricks entities. | `{` `alert_id: 81191d77-184f-4c4e-9998-b6a4b5f4cef1,` `sql_query_id: null,` `dashboard_id: null,` `notebook_id: null,` `job_info: {`  `job_id: 12781233243479,`  `job_run_id: null,`  `job_task_run_id: 110373910199121` `},` `legacy_dashboard_id: null,` `genie_space_id: null` `}` |
| `query_parameters` | struct | A struct containing named and positional parameters used in parameterized queries. Named parameters are represented as key-value pairs mapping parameter names to values. Positional parameters are represented as a list where the index indicates the parameter position. Only one type (named or positional) can be present at a time. | `{` `named_parameters: {`  `"param-1": 1,`  `"param-2": "hello"` `},` `pos_parameters: null,` `is_truncated: false` `}` |
| `executed_as` | string | The name of the user or service principal whose privilege was used to run the statement. | `example@databricks.com` |
| `executed_as_user_id` | string | The ID of the user or service principal whose privilege was used to run the statement. | `2967555311742259` |
| `query_tags` | `map<string, string>` | Custom key-value tags applied to the query for grouping, filtering, and cost attribution. Tags can be set using session configuration parameters or the `SET QUERY_TAGS` SQL statement. Key-only tags have a `null` value. This column is only populated for queries run on SQL warehouses. See [Query tags](<../../09_Data_warehousing/query_tags/_index.md>). | `{` `"team": "engineering",` `"cost_center": "701",` `"env": "prod"` `}` |
