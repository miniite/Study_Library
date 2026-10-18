---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/compute_33be0a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Choose a SQL warehouse for an alert

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/compute)

<!-- explainer:start -->
> **From Microsoft Learn** - Choose and size the SQL warehouse that runs a Databricks SQL alert so that scheduled evaluations are reliable and cost-efficient.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/compute](https://learn.microsoft.com/en-us/azure/databricks/sql/user/alerts/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each alert runs on a SQL warehouse that you select when you create or edit it. The warehouse you select affects alert latency, reliability, and cost.

## Select or change the warehouse

You can specify the warehouse that runs your alert's queries when you [create an alert](<create.md>). The compute selector shows the selected warehouse and its status.

![The compute selector](<../_media/compute_selector_0a2109_515a1c.png>)

To change the warehouse for an existing alert:

1. Click ![Alerts Icon](<../_media/alerts_icon_0bd986_b59768.png>) **Alerts** in the sidebar and click the alert you want to edit.
2. Click **Edit**.
3. Click the compute selector to view the current warehouse.
4. Click a different warehouse to select it.

## Recommended warehouse type

For most alerts, use a serverless SQL warehouse. Serverless warehouses have low startup time, which keeps alert latency low when an alert runs on a schedule against a stopped warehouse. Pro and classic warehouses can take longer to start, which can delay alert evaluations.

For sizing, choose the smallest warehouse that runs your alert query reliably. To compare warehouse types, see [SQL warehouse types](<../18_Compute/warehouse_types.md>).

## Warehouse behavior at scheduled run time

If the selected warehouse is stopped when the alert is scheduled to run, Databricks SQL starts the warehouse automatically and runs the query. The alert evaluation includes any startup delay. If the warehouse cannot start, the alert returns an `ERROR` status.

If the selected warehouse is deleted or you lose access to it, the alert returns an `ERROR` status until you select a different warehouse.

## Cost implications

Frequent alert schedules can keep a SQL warehouse active for long periods, which contributes to SQL warehouse compute costs. To manage costs:

- Use a serverless SQL warehouse with a short auto-stop interval. Serverless warehouses bill only for active query time.
- Avoid running alerts more frequently than the underlying data changes. An alert that checks for new data every minute against a table that updates hourly creates unnecessary compute load.
- Group multiple alerts on the same warehouse so a single warehouse start serves them all.

For more about SQL warehouse types, sizing, and pricing, see [Connect to a SQL warehouse](<../18_Compute/sql_warehouse.md>).
