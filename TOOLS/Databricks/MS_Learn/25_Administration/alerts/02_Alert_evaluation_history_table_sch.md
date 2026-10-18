---
id: "TOOLS/Databricks/MS_Learn/25_Administration/alerts/02_Alert_evaluation_history_table_sch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Alert system tables reference - Alert evaluation history table schema

[← Requirements + Alert configuration table schema](<01_Requirements_Alert_configuration_t.md>) · [Sample queries →](<03_Sample_queries.md>) · section 2/3 of [Alert system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - A reference guide for the alert system tables that track alert configuration and evaluation history.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `system.alert.alert_evaluation_history` table records one row for each alert evaluation, capturing the evaluated state and related statistics.

**Table path**: This system table is located at `system.alert.alert_evaluation_history`.

The `system.alert.alert_evaluation_history` table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account. | `23e22ba4-87b9-4cc2` `-9770-d10b894b7118` |
| `workspace_id` | string | The ID of the workspace where the alert is defined. | `1234567890123456` |
| `alert_id` | string | The ID of the evaluated alert. Joins to `alert_id` in `system.alert.alerts`. | `2762099691916865` |
| `job_id` | string | The ID of the job that ran the alert. Joins to `job_id` in `system.lakeflow.jobs`. `NULL` when the alert runs on its own schedule instead of as part of a job. Use a `LEFT JOIN` when you query against `system.lakeflow.jobs`. | `906851285941474` |
| `task_key` | string | The reference key for the task within the job. Joins to `task_key` in `system.lakeflow.job_tasks`. `NULL` when the alert runs on its own schedule instead of as part of a job. Use a `LEFT JOIN` when you query against `system.lakeflow.job_tasks`. | `evaluate_alert` |
| `alert_run_id` | string | The ID of the alert evaluation run. | `4104302562320643` |
| `evaluated_state` | string | The evaluated state of the alert. Possible values are `OK`, `TRIGGERED`, and `ERROR`. | `TRIGGERED` |
| `evaluated_source_result` | struct | A struct that represents the source value produced by the evaluation. | `{` `double_value: 1.25` `}` |
| `evaluated_threshold_result` | struct | A struct that represents the threshold value from the evaluation, or the static value set in the alert configuration. | `{` `double_value: 1.25` `}` |
| `error_code` | string | The error code if the evaluation failed with an error. | `INTERNAL_ERROR` |
| `error_message` | string | The user-visible error message if the evaluation failed with an error. | `Query execution failed` |
| `notified_subscriptions` | array | An array of the subscribers that were successfully notified. Each subscriber is identified by a user email or a notification destination ID. | `[` `{`  `user_email: example@databricks.com,`  `destination_id: null` `}` `]` |
| `failed_subscriptions` | array | An array of the subscribers whose notifications failed to send. Each subscriber is identified by a user email or a notification destination ID. | `[` `{`  `user_email: example@databricks.com,`  `destination_id: null` `}` `]` |
| `start_time` | timestamp | The time the evaluation started. Time zone information is recorded at the end of the value with `+00:00` representing UTC. | `2023-01-01T01:01:01.123+00:00` |
| `end_time` | timestamp | The time the evaluation ended. Time zone information is recorded at the end of the value with `+00:00` representing UTC. | `2023-01-01T01:01:01.123+00:00` |
