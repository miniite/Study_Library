---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/legacy/04_Notification_frequency"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are legacy alerts? - Notification frequency

[← Alert aggregations](<03_Alert_aggregations.md>) · [Configure alert permissions and transfer alert ownership →](<05_Configure_alert_permissions_and_tr.md>) · section 4/5 of [What are legacy alerts?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use legacy Databricks SQL alerts to periodically run queries, evaluate defined conditions, and send notifications if a condition is met.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks sends notifications to your chosen notification destinations whenever it detects
that the Alert status has changed from `OK` to `TRIGGERED` or vice versa.
Consider this example where an Alert is configured on a query that is scheduled
to run once daily. The daily status of the Alert appears in the following table.
Prior to Monday the alert status was `OK`.

| Day | Alert Status |
| --- | --- |
| Monday | OK |
| Tuesday | OK |
| Wednesday | TRIGGERED |
| Thursday | TRIGGERED |
| Friday | TRIGGERED |
| Saturday | TRIGGERED |
| Sunday | OK |

If the notification frequency is set to `Just Once`, Databricks sends a
notification on Wednesday when the status changed from `OK` to `TRIGGERED` and
again on Sunday when it switches back. It does not send alerts on Thursday,
Friday, or Saturday unless you specifically configure it to do so because the
Alert status did not change between executions on those days.
