---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/legacy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are legacy alerts?

**Learn page, split into 5 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy)

<!-- explainer:start -->
> **From Microsoft Learn** - Use legacy Databricks SQL alerts to periodically run queries, evaluate defined conditions, and send notifications if a condition is met.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Legacy alerts are the first version of Databricks SQL alerts, which function to periodically run queries, evaluate defined conditions, and send notifications if a condition is met. You can set up alerts to monitor your business and send notifications when reported data falls outside of expected limits. Scheduling an alert executes its underlying query and checks the alert criteria. This is independent of any schedule that might exist on the underlying query.

Note

The latest version of Databricks SQL alerts unifies all aspects of creating and managing alerts in a single UI. To learn more, see [Databricks SQL alerts](<../alerts.md>).

## Sections (read in order)

1. [View and organize alerts](<01_View_and_organize_alerts.md>)
2. [Create an alert](<02_Create_an_alert.md>)
3. [Alert aggregations](<03_Alert_aggregations.md>)
4. [Notification frequency](<04_Notification_frequency.md>)
5. [Configure alert permissions and transfer alert ownership](<05_Configure_alert_permissions_and_tr.md>)
