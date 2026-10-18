---
id: "TOOLS/Databricks/MS_Learn/19_Apps/monitor/03_Operational_monitoring"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Logging and Monitoring for Databricks Apps - Operational monitoring

[← Security monitoring with system tables](<02_Security_monitoring_with_system_ta.md>) · [Monitor app insights →](<04_Monitor_app_insights.md>) · section 3/4 of [Logging and Monitoring for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Monitor logs and audit events for your Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/monitor](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use system tables to monitor operational aspects of your apps, such as cost and resource usage.

### Monitor app costs

Monitor Databricks Apps costs using the `system.billing.usage` table. Use the following query to get accurate cost information for apps per day or month:

```sql
-- Get Databricks Apps cost by app per day for the last 30 days
SELECT
  us.usage_date,
  us.usage_metadata.app_id,
  us.usage_metadata.app_name,
  SUM(us.usage_quantity) AS dbus,
  SUM(us.usage_quantity * lp.pricing.effective_list.default) AS dollars
FROM
  system.billing.usage us
LEFT JOIN system.billing.list_prices lp
  ON lp.sku_name = us.sku_name
  AND us.usage_start_time BETWEEN lp.price_start_time AND COALESCE(lp.price_end_time, NOW())
WHERE
  billing_origin_product = 'APPS'
  AND us.usage_unit = 'DBU'
  AND us.usage_date >= DATE_SUB(NOW(), 30)
GROUP BY ALL
```

Databricks Apps supports usage policies to help track costs. For information about configuring usage policies, see [Attribute usage with serverless usage policies](<../../25_Administration/budget_policies.md>).
