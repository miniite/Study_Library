---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/updates/02_Pipeline_refresh_semantics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/updates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a pipeline update - Pipeline refresh semantics

[← What is a pipeline update?](<01_What_is_a_pipeline_update.md>) · [Start a pipeline update for failed tables →](<03_Start_a_pipeline_update_for_failed.md>) · section 2/7 of [Run a pipeline update](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - A Lakeflow pipeline update starts compute, validates source code, and refreshes tables. Trigger updates manually, on a schedule, or programmatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/updates](https://learn.microsoft.com/en-us/azure/databricks/ldp/updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table describes the default refresh, full refresh, and reset checkpoints behavior for materialized views and streaming tables:

| Update type | Materialized view | Streaming table |
| --- | --- | --- |
| Refresh (default) | Updates results to reflect the current results of the defining query. Azure Databricks examines the cost and performs an incremental refresh when it is more efficient. See [Incremental refresh for materialized views](<../incremental_refresh/_index.md>) | Processes new records through the logic defined in streaming tables and flows. |
| Full refresh | Recomputes results to reflect the current results of the defining query. | Clears data from streaming tables, clears checkpoints from flows, and reprocesses all records from the data source. See [Full refresh for streaming tables](<../full_refresh_st.md>) |
| Reset streaming flow checkpoints | Not applicable to materialized views. | Clears checkpoints from flows but does not clear data from streaming tables, then reprocesses all records from the data source. |

By default, all materialized views and streaming tables in a pipeline refresh with each update. You can optionally omit tables from updates using the following features:

- **Select tables for refresh**: Use this UI to add or remove materialized views and streaming tables before running an update. See [Start a pipeline update for selected tables](#refresh-selection).
- **Refresh failed tables**: Start an update for failed materialized views and streaming tables, including downstream dependencies. See [Start a pipeline update for failed tables](#refresh-failed).

Both of these features support default refresh semantics or full refresh. You can optionally use the **Select tables for refresh** dialog to exclude additional tables when running a refresh for failed tables.

For streaming tables, you can choose to clear the streaming checkpoints for selected flows and not the data from the associated streaming tables. To clear the checkpoints for selected flows, use the Databricks REST API to start a refresh. See [Start a pipeline update to clear selective streaming flows' checkpoints](#reset-checkpoints).

### When to use a full refresh

Databricks recommends running full refreshes only when necessary. A full refresh always reprocesses all records from the specified data sources through the logic that defines the dataset. The time and resources to complete a full refresh are correlated to the size of the source data.

Materialized views return the same results whether default or full refresh is used. Using a full refresh with streaming tables resets all state processing and checkpoint information and can result in dropped records if input data is no longer available. See [Full refresh for streaming tables](<../full_refresh_st.md>)

Databricks only recommends full refresh when the input data sources contain the data needed to recreate the desired state of the table or view. Consider the following scenarios where input source data is no longer available and the outcome of running a full refresh:

| Data source | Reason input data is absent | Outcome of full refresh |
| --- | --- | --- |
| Kafka | Short retention threshold | Records no longer present in the Kafka source are dropped from the target table. |
| Files in object storage | Lifecycle policy | Data files no longer present in the source directory are dropped from the target table. |
| Records in a table | Deleted for compliance | Only records present in the source table are processed. |

To prevent full refreshes from being run on a table or view, set the table property `pipelines.reset.allowed` to `false`. See [Pipeline table properties](<../properties/_index.md>). You can also use an [append flow](<../flows.md#append-flows>) to append data to an existing streaming table without requiring a full refresh.

## Start a pipeline update for selected tables

You can optionally reprocess data for only selected tables in your pipeline. For example, during development, you only change a single table and want to reduce testing time, or a pipeline update fails and you want to refresh only the [failed tables](#refresh-failed).

The Lakeflow Pipelines Editor has options for reprocessing a source file, selected tables, or a single table. For details, see [Run pipeline code](<../multi_file_editor/_index.md>).
