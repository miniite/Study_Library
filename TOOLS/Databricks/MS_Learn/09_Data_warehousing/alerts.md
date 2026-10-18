---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/alerts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL alerts

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Databricks SQL alerts to periodically run queries, evaluate defined conditions, and send notifications if a condition is met.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks SQL alerts run queries on a schedule and notify you when a condition that you define is met against the query result. When you schedule an alert, its associated query runs and the condition is evaluated. You can also view an alert history to review the results of past evaluations.

To learn how to work with legacy alerts instead, see [What are legacy alerts?](<legacy/_index.md>).

## What you can do with alerts

Alerts let you monitor any SQL query result on a schedule. Use them to track business KPIs, monitor data quality, watch cost trends, and catch operational issues across your Azure Databricks workloads. Common patterns across Azure Databricks include:

- **Monitor business metrics in metric views**: Reference a Unity Catalog metric view by its fully qualified name in the alert query to monitor governed business metrics. See [Alert on metric views](<query_patterns.md#metric-views>).
- **Detect data quality issues and anomalies**: Pair alerts with Unity Catalog data quality monitors and anomaly detection so an unexpected metric, distribution shift, or profile change sends a notification. See [Alerts for anomaly detection](<../27_Unity_Catalog/alerts.md>) and [Profile alerts](<../27_Unity_Catalog/monitor_alerts.md>).
- **Track usage and cost**: Build alerts on system tables for serverless billing or ingestion to catch unexpected spend. See [Monitor the cost of serverless compute](<../25_Administration/serverless_billing/_index.md>) and [Monitor managed ingestion pipeline cost](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/monitor-costs).
- **Watch SQL warehouse and query health**: Alert on warehouse events or query history to catch slow queries, failed sessions, or capacity issues. See [Example queries for monitoring SQL warehouse activity](<../18_Compute/queries.md>) and [Warehouse events system table reference](<../25_Administration/warehouse_events/_index.md>).
- **Audit access and security events**: Alert on audit log queries to flag unusual workspace activity. See [Monitor Genie Agents usage with audit logs and alerts](<../11_Genie/audit.md>).
- **Catch failures in agents**: Alert on agent quality metrics so failures and emerging issues surface during development and operation. See [Set up production monitoring](<../13_Develop_agents/production_monitoring/_index.md>).
- **Run an alert as a task in Lakeflow Jobs**: Add an alert as a task so condition checks run on a pipeline trigger and downstream tasks can branch on the result. See [SQL alert task for jobs](<../07_Data_Engineering/alert.md>).

## Get started with alerts

The following pages cover the most common alert tasks, from authoring a new alert to ongoing management:

| Topic | Description |
| --- | --- |
| [Create an alert](<create.md>) | Walk through the alert editor end-to-end. Includes advanced settings and notification template customization. |
| [SQL alert webhook payload](<webhook_payload.md>) | Review the JSON payload that an alert sends to a webhook notification destination after a state change. |
| [Manage alerts](<manage.md>) | Find alerts on the listing page, share them, transfer ownership, and track changes with Azure Databricks Git folders. |
| [Run alerts as tasks in Lakeflow Jobs](<../07_Data_Engineering/alert.md>) | Add a Databricks SQL alert as a task in a job so condition checks run on a pipeline trigger and downstream tasks can branch on the result. |
| [Alert query patterns](<query_patterns.md>) | SQL patterns for aggregations, multicolumn conditions, and metric views. |

## Differences from legacy alerts

The latest version of Databricks SQL alerts behaves differently from legacy alerts in a few key ways:

- **Query reuse**: An existing saved SQL query cannot be reused when creating an alert. Each alert owns its query definition, which can be authored directly in the new alert editor.
- **Alert status values**: Alert states are simplified and alerts no longer support the `UNKNOWN` status from legacy alerts. Evaluations resolve to `OK`, `TRIGGERED`, or `ERROR`.

You can continue to use both the latest alerts and legacy alerts side by side while you transition.
