---
id: "TOOLS/Databricks/MS_Learn/25_Administration/alerts/01_Requirements_Alert_configuration_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Alert system tables reference - Requirements + Alert configuration table schema

[← overview](<_index.md>) · [Alert evaluation history table schema →](<02_Alert_evaluation_history_table_sch.md>) · section 1/3 of [Alert system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - A reference guide for the alert system tables that track alert configuration and evaluation history.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

By default, only users with both the account admin and metastore admin roles have access to the alert system tables. To share a table's data with a user or group, Databricks recommends creating a dynamic view for each user or group. See [Create a dynamic view](<../../06_Data_guides/dynamic.md>).

The `system.alert.alerts` table is a slow-changing dimension table. Each row captures the configuration of an alert at a point in time, so a single alert has multiple rows when its configuration changes.

**Table path**: This system table is located at `system.alert.alerts`.

The `system.alert.alerts` table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account. | `23e22ba4-87b9-4cc2` `-9770-d10b894b7118` |
| `workspace_id` | string | The ID of the workspace where the alert is defined. | `1234567890123456` |
| `alert_id` | string | The ID of the alert. | `2762099691916865` |
| `display_name` | string | The display name of the alert. | `Test Alert` |
| `owned_by` | string | The username of the alert owner. Set to `Unavailable` if the user has been deleted. | `example@databricks.com` |
| `compute` | struct | A struct that represents the compute resource attached to the alert. The `type` value is either `WAREHOUSE` or `SERVERLESS_COMPUTE`. | `{` `type: WAREHOUSE,` `cluster_id: NULL,` `warehouse_id: 802f6d5283291c0d` `}` |
| `run_as` | string | The ID of the user or service principal whose credentials are used to run the alert. | `2967555311742259` |
| `schedule` | struct | A struct that represents the alert's schedule, including its pause status, cron schedule, and time zone. | `{` `pause_status: UNPAUSED,` `quartz_cron_schedule: 0 0 10 * * ?,` `timezone_id: UTC` `}` |
| `evaluation_source` | struct | A struct that represents the source column from the query result used to evaluate the alert, including the aggregation applied to it. | `{` `aggregation: SUM,` `display: x,` `name: x` `}` |
| `evaluation_comparison_operator` | string | The operator used to compare the source value against the threshold during evaluation. For example: `GREATER_THAN`, `LESS_THAN`, and `EQUAL`. | `LESS_THAN` |
| `evaluation_threshold` | struct | A struct that represents the threshold the source value is compared against. The threshold is either a static value or another column. | `{` `value: {`  `double_value: 1.25` `}` `}` |
| `evaluation_empty_result_state` | string | The state the alert reports when the query returns an empty result. Possible values are `OK`, `TRIGGERED`, and `ERROR`. | `OK` |
| `notify_on_ok` | boolean | Whether to notify subscribers when the alert returns to the `OK` state. | `true` |
| `retrigger_seconds` | int | The number of seconds the alert waits after being triggered before it can trigger again. If `0`, the alert does not trigger again. | `0` |
| `subscriptions` | array | An array of the subscribers that receive the alert notification. Each subscriber is identified by a user email or a notification destination ID. | `[` `{`  `user_email: example@databricks.com,`  `destination_id: null` `}` `]` |
| `change_time` | timestamp | The time the configuration was last changed. Time zone information is recorded at the end of the value with `+00:00` representing UTC. | `2023-01-01T01:01:01.123+00:00` |
| `create_time` | timestamp | The time the alert was created. Time zone information is recorded at the end of the value with `+00:00` representing UTC. | `2023-01-01T01:01:01.123+00:00` |
| `delete_time` | timestamp | The time the alert was permanently deleted. Alerts moved to trash are not recorded. Time zone information is recorded at the end of the value with `+00:00` representing UTC. | `2023-01-01T01:01:01.123+00:00` |
