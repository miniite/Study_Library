---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/monitor_usage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/monitor-usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor dashboard usage

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/monitor-usage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to monitor dashboard usage with audit logs and system tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/monitor-usage](https://learn.microsoft.com/en-us/azure/databricks/dashboards/monitor-usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page has sample queries that admins can use to monitor activity associated with dashboards. All queries access the audit logs table, which is a system table that stores records for all audit events from workspaces in your region.

Users with both the account admin and metastore admin roles have access to system tables by default. These admins can grant access to other users. See [Grant access to system tables](<../25_Administration/system_tables/_index.md>).

See [System tables reference](<../25_Administration/system_tables/_index.md>). For a comprehensive reference of available audit log services and events, see [Diagnostic log reference](<../25_Administration/audit_logs_05dc40/_index.md>).

## Monitor draft and published dashboards

The examples in this section demonstrate how to retrieve audit logs for common questions about dashboard activity.

### How many dashboards were created in the past week?

The following query returns the number of dashboards that were created in your workspace over the past week.

```sql
SELECT
  action_name,
  COUNT(action_name) as num_dashboards
FROM
  system.access.audit
WHERE
  action_name = "createDashboard"
  AND event_date >= current_date() - interval 7 days
GROUP BY
  action_name
```

The following image shows example query results:

![Sample query results showing the number of dashboards created in the previous week.](<../_media/audit_create_query_result_20cd82_b9acc1.png>)

### What are the dashboard IDs associated with the most popular dashboards?

Most examples in this article focus on auditing activity on a specific dashboard. You can use audit logs to retrieve specific dashboard IDs. The following query retrieves dashboards with the most views by counting the `getDashboard` and `getPublishedDashboard` actions associated with the IDs.

```sql
SELECT
  request_params.dashboard_id as dashboard_id,
  COUNT(*) AS view_count
FROM
  system.access.audit
WHERE
  action_name in ("getDashboard", "getPublishedDashboard")
GROUP BY
  dashboard_id
ORDER BY
  view_count DESC
```

The following image shows example query results:

![Sample query results showing dashboard IDs and a view count.](<../_media/audit_id_view_count_acbc95_1777eb.png>)

### How many times was this dashboard viewed in the past week?

The following query uses a specific `dashboard_id` to show the number of times the dashboard was viewed in the past week. The `action_name` column shows whether the draft or published dashboard was accessed. `getPublishedDashboard` refers to views of the published dashboard. `getDashboard` refers to views of the draft dashboard.

For this query, the dashboard ID is provided as a parameter. To learn more about using dashboard parameters, see [Work with dashboard parameters](<parameters/_index.md>). To get the `dashboard_id` for a specific dashboard, see [Dashboard URL and ID](<../05_Workspace_UI/workspace_details.md#workspace-dashboard-url>).

```sql
SELECT
  action_name,
  COUNT(action_name) as view_count
FROM
  system.access.audit
WHERE
  request_params.dashboard_id = :dashboard_id
  AND event_date >= current_date() - interval 7 days
  AND action_name in ("getDashboard", "getPublishedDashboard")
GROUP BY action_name
```

The following image shows example query results:

![Sample query results showing dashboard views by action name.](<../_media/view_count_by_action_type_5335de_6cc30f.png>)

### What's the number of views by user in the past day?

The following query identifies the number of times a viewer has accessed a dashboard in the past day. The results include whether the user accessed the published dashboard (`getPublishedDashboard`) or the draft dashboard (`getDashboard`).

```sql
SELECT
  user_identity.email as username,
  COUNT(user_identity.email) as num_views,
  action_name
FROM
  system.access.audit
WHERE
  service_name = 'dashboards'
AND action_name in ('getDashboard', 'getPublishedDashboard')
AND event_time > now() - interval '1 day'
GROUP BY username, action_name
```

The following image shows example query results:

![Sample query results showing dashboard views by user and action name.](<../_media/audit_view_count_by_user_6c3a8a_fa8887.png>)

### Who were the top viewers in the past week?

The following query identifies the users who view a specific dashboard most frequently in the past week. It also shows whether those views were on draft or published dashboards. For this query, the dashboard ID is provided as a parameter. To learn more about using dashboard parameters, see [Work with dashboard parameters](<parameters/_index.md>).

```sql
SELECT
  user_identity.email as user_email,
  action_name,
  COUNT(action_name) as view_count
FROM
  system.access.audit
WHERE
  request_params.dashboard_id = :dashboard_id
  AND event_date >= current_date() - interval 7 days
  AND action_name in ("getDashboard", "getPublishedDashboard")
GROUP BY action_name, user_email
```

The following image shows example query results:

![Sample query results showing dashboard views by user and action name.](<../_media/audit_view_count_by_user_6c3a8a_fa8887.png>)

## Monitor embedded dashboards

You can monitor activity on [embedded dashboards](<embedding.md>) using the audit logs for workspace events. To learn about other workspace events that appear in the audit log, see [Workspace events](<../25_Administration/audit_logs_05dc40/_index.md>).

The following query retrieves details for dashboards that have been embedded in external websites or applications.

```sql
SELECT
  request_params.settingTypeName,
  source_ip_address,
  user_identity.email,
  action_name,
  request_params
FROM
  system.access.audit
WHERE
  request_params.settingTypeName ilike "aibi%"
```

The following image shows example query results:

![Sample query results showing details for embedded dashboards.](<../_media/audit_embed_dash_955292_1a37ae.png>)

## Set up alerts

You can set alerts to automate this type of monitoring. See [Create an alert](<../09_Data_warehousing/create.md#create-alert>) to learn how to set an alert on a specific threshold.
