---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/02_alert"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - alert

[← Supported resources](<01_Supported_resources.md>) · [app →](<03_app.md>) · section 2/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The alert resource defines a [SQL alert (v2)](https://docs.databricks.com/api/workspace/alertsv2/createalert).

Alerts are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.alerts](https://databricks.github.io/cli/python/databricks.bundles.alerts.html).

*Added in Databricks CLI version 0.279.0*

```yaml
alerts:
  <alert-name>:
    <alert-field-name>: <alert-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `custom_description` | String | Optional. Custom description for the alert. Supports mustache template. *Added in Databricks CLI version 0.279.0* |
| `custom_summary` | String | Optional. Custom summary for the alert. Supports mustache template. *Added in Databricks CLI version 0.279.0* |
| `display_name` | String | Required. The display name of the alert, for example, `Example alert`. *Added in Databricks CLI version 0.279.0* |
| `evaluation` | Map | Required. The evaluation configuration for the alert. See [alert.evaluation](#alert-evaluation). *Added in Databricks CLI version 0.279.0* |
| `file_path` | String | The local file path of the alert asset. *Added in Databricks CLI version 0.282.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.279.0* |
| `parent_path` | String | Optional. The workspace path of the folder containing the alert. Can only be set on create, and cannot be updated. Example: `/Users/someone@example.com`. *Added in Databricks CLI version 0.279.0* |
| `permissions` | Sequence | The alert permissions. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 0.279.0* |
| `query_text` | String | Required. Text of the query to be run, for example, `SELECT 1`. *Added in Databricks CLI version 0.279.0* |
| `run_as` | Map | Optional. Specifies the identity that will be used to run the alert. This field allows you to configure alerts to run as a specific user or service principal. See [run\_as](<../reference_7081ff/_index.md>).   - For user identity: Set `user_name` to the email of an active workspace user. Users can only set this to their own email. - For service principal: Set `service_principal_name` to the application ID. Requires the servicePrincipal/user role. If not specified, the alert will run as the request user.   *Added in Databricks CLI version 0.279.0* |
| `schedule` | Map | Required. The schedule configuration for the alert. See [alert.schedule](#alert-schedule). *Added in Databricks CLI version 0.279.0* |
| `warehouse_id` | String | Required. ID of the SQL warehouse attached to the alert, for example, `a7066a8ef796be84`. *Added in Databricks CLI version 0.279.0* |

### alert.evaluation

**`Type: Map`**

The evaluation configuration for the alert.

| Key | Type | Description |
| --- | --- | --- |
| `comparison_operator` | String | The operator used for comparison in the alert evaluation. |
| `empty_result_state` | String | The alert state if the result is empty. Avoid setting this field to `UNKNOWN` because `UNKNOWN` state is planned to be deprecated. |
| `notification` | Map | The user or other destination to notify when the alert is triggered. See [alert.evaluation.notification](#alert-evaluation-notification). |
| `source` | Map | The source column from the result to use to evaluate the alert. See [alert.evaluation.source](#alert-evaluation-source). |
| `threshold` | Map | The threshold to use for alert evaluation. This can be a column or a value. See [alert.evaluation.threshold](#alert-evaluation-threshold). |

#### alert.evaluation.notification

**`Type: Map`**

The user or other destination to notify when the alert is triggered.

| Key | Type | Description |
| --- | --- | --- |
| `notify_on_ok` | Boolean | Optional. Whether to notify alert subscribers when alert returns back to normal. |
| `retrigger_seconds` | Integer | Optional. Number of seconds an alert waits after being triggered before it is allowed to send another notification. If set to `0` or omitted, the alert will not send any further notifications after the first trigger. Setting this value to `1` allows the alert to send a notification on every evaluation where the condition is met, effectively making it always retrigger for notification purposes. |
| `subscriptions` | Sequence | Optional. Unordered list of notification subscriptions. See [alert.evaluation.notification.subscriptions](#alert-evaluation-notification-subscriptions). |

##### alert.evaluation.notification.subscriptions

**`Type: Sequence`**

An unordered list of notification subscriptions.

Each item in the list is an `AlertSubscription`:

| Key | Type | Description |
| --- | --- | --- |
| `destination_id` | String | The ID of the notification destination. |
| `user_email` | String | The email address of the user to notify. |

#### alert.evaluation.source

**`Type: Map`**

Source column from result to use to evaluate the alert.

| Key | Type | Description |
| --- | --- | --- |
| `aggregation` | String | The aggregation method to apply to the source column. Valid values are `SUM`, `COUNT`, `COUNT_DISTINCT`, `AVG`, `MEDIAN`, `MIN`, `MAX`, `STDDEV` |
| `display` | String | The display name for the source column. |
| `name` | String | The name of the source column from the query result. |

#### alert.evaluation.threshold

**`Type: Map`**

Threshold to use for alert evaluation, can be a column or a value.

| Key | Type | Description |
| --- | --- | --- |
| `column` | Map | Column reference to use as the threshold. See [alert.evaluation.source](#alert-evaluation-source). |
| `value` | Map | Literal value to use as the threshold. See [alert.evaluation.threshold.value](#alert-evaluation-threshold-value). |

##### alert.evaluation.threshold.value

**`Type: Map`**

Literal value to use as the threshold. Specify one of the following value types.

| Key | Type | Description |
| --- | --- | --- |
| `bool_value` | Boolean | Optional. Boolean value for the threshold, for example, `true`. |
| `double_value` | Double | Optional. Numeric value for the threshold, for example, `1.25`. |
| `string_value` | String | Optional. String value for the threshold, for example, `test`. |

### alert.schedule

**`Type: Map`**

The schedule configuration for the alert.

| Key | Type | Description |
| --- | --- | --- |
| `pause_status` | String | Optional. Whether this schedule is paused or not. Valid values: `UNPAUSED`, `PAUSED`. Default: `UNPAUSED`. |
| `quartz_cron_schedule` | String | Required. A cron expression using quartz syntax that specifies the schedule for this pipeline. The quartz format is described in [quartz scheduler format](http://www.quartz-scheduler.org/documentation/quartz-2.1.7/tutorials/tutorial-lesson-06.html). |
| `timezone_id` | String | Required. A Java timezone id. The schedule will be resolved using this timezone. This will be combined with the `quartz_cron_schedule` to determine the schedule. See [SET TIME ZONE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-conf-mgmt-set-timezone) for details. |

#### Examples

The following example configuration defines an alert with a simple evaluation:

```yaml
resources:
  alerts:
    my_alert:
      display_name: my_alert
      evaluation:
        comparison_operator: EQUAL
        source:
          name: '1'
        threshold:
          value:
            double_value: 2
      query_text: select 2
      schedule:
        quartz_cron_schedule: '44 19 */1 * * ?'
        timezone_id: Europe/Amsterdam
      warehouse_id: 799f096837fzzzz4
```

The following example configuration defines an alert with permissions that evaluates using aggregation and sends notifications:

```yaml
resources:
  alerts:
    my_alert:
      permissions:
        - level: CAN_MANAGE
          user_name: someone@example.com
      custom_summary: 'My alert'
      display_name: 'My alert'
      evaluation:
        comparison_operator: 'EQUAL'
        notification:
          notify_on_ok: false
          retrigger_seconds: 1
        source:
          aggregation: 'MAX'
          display: '1'
          name: '1'
        threshold:
          value:
            double_value: 2
      query_text: 'select 2'
      schedule:
        pause_status: 'UNPAUSED'
        quartz_cron_schedule: '44 19 */1 * * ?'
        timezone_id: 'Europe/Amsterdam'
      warehouse_id: 799f096837fzzzz4
```
