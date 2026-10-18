---
id: "TOOLS/Databricks/MS_Learn/25_Administration/warehouse_events/01_Logged_warehouse_event_types_Wareh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouse-events"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Warehouse events system table reference - Logged warehouse event types + Warehouse events schema

[← overview](<_index.md>) · [Sample queries →](<02_Sample_queries.md>) · section 1/2 of [Warehouse events system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to analyze the warehouse events system table to monitor your SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouse-events](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouse-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Logged warehouse event types

This system table logs the following types of events:

- `SCALED_UP`: A new cluster was added to the warehouse.
- `SCALED_DOWN`: A cluster was removed from the warehouse.
- `STOPPING`: The warehouse is in the process of stopping.
- `RUNNING`: The warehouse is actively running.
- `STARTING`: The warehouse is in the process of starting up.
- `STOPPED`: The warehouse has completely stopped running.

The `warehouse_events` system table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the Azure Databricks account. | `7af234db-66d7-4db3-bbf0-956098224879` |
| `workspace_id` | string | The ID of the workspace where the warehouse is deployed. | `123456789012345` |
| `warehouse_id` | string | The ID of SQL warehouse the event is related to. | `123456789012345` |
| `event_type` | string | The type of warehouse event. Possible values are `SCALED_UP`, `SCALED_DOWN`, `STOPPING`, `RUNNING`, `STARTING`, and `STOPPED`. | `SCALED_UP` |
| `cluster_count` | integer | The number of clusters that are actively running. | `2` |
| `event_time` | timestamp | Timestamp of when the event took place in UTC. | `2023-07-20T19:13:09.504Z` |
