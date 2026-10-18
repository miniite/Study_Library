---
id: "TOOLS/Databricks/MS_Learn/25_Administration/warehouse_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouse-events"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Warehouse events system table reference

**Learn page, split into 2 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouse-events)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to analyze the warehouse events system table to monitor your SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouse-events](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouse-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you learn how to use the warehouse events system table to monitor and manage the SQL warehouses in your workspaces. This table records a row for every time a warehouse starts, stops, runs, and scales up and down. You can use the sample queries in this article with alerts to keep you informed of changes to your warehouses.

**Table path**: This system table is located at `system.compute.warehouse_events`.

## Sections (read in order)

1. [Logged warehouse event types + Warehouse events schema](<01_Logged_warehouse_event_types_Wareh.md>)
2. [Sample queries](<02_Sample_queries.md>)
