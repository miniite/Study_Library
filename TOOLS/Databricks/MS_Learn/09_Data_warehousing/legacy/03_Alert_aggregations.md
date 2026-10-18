---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/legacy/03_Alert_aggregations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are legacy alerts? - Alert aggregations

[← Create an alert](<02_Create_an_alert.md>) · [Notification frequency →](<04_Notification_frequency.md>) · section 3/5 of [What are legacy alerts?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use legacy Databricks SQL alerts to periodically run queries, evaluate defined conditions, and send notifications if a condition is met.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An aggregation on an alert works by modifying the original SQL in the query attached to the alert. The alert wraps the original query text in a common table expression (CTE) and performs a wrapping aggregation query on it to aggregate the query result.

As an example, a `SUM` aggregation on an alert attached to a query with text `SELECT 1 AS column_name` means that whenever the alert is refreshed, the modified SQL that runs would be: `WITH q AS (SELECT 1 AS column_name) SELECT SUM(column_name) FROM q`.

This means that the original query result (pre-aggregated) cannot be shown in an alert custom body (with parameters such as `QUERY_RESULT_ROWS` and `QUERY_RESULT_COLS`) whenever there is an aggregation on an alert. Instead, those variables will only display the final, post-aggregation query result.

Note

All trigger conditions related to aggregations are not supported by the API.

## Alert on multiple columns

To set an alert based on multiple columns of a query, your query can implement the alert logic and
return a boolean value for the alert to trigger on. For example:

```sql
SELECT CASE WHEN drafts_count > 10000 AND archived_count > 5000 THEN 1 ELSE 0 END
FROM (
SELECT sum(CASE WHEN is_archived THEN 1 ELSE 0 END) AS archived_count,
sum(CASE WHEN is_draft THEN 1 ELSE 0 END) AS drafts_count
FROM queries) data
```

This query returns `1` when `drafts_count > 10000 and archived_count > 5000`.
Then you can configure the alert to trigger when the value is `1`.

## Alert on metric views

Because metric views are designed to track and measure core business metrics, they couple well with alerts so that you can be automatically notified when a metric falls outside of an expected range. To set an alert on a metric view, you must first write and save a query on the metric view. See  [Query a metric view](<../write_queries.md#query-metric-view>). When you set an alert, choose the saved query on your metric view as the target query. For details instructions about creating an alert, see [Create an alert](#create-alert).
