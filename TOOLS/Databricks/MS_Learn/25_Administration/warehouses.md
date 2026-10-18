---
id: "TOOLS/Databricks/MS_Learn/25_Administration/warehouses"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouses"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Warehouses system table reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouses)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to analyze the warehouses system table to monitor your SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouses](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/warehouses); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you learn how to use the warehouses system table to monitor and manage the SQL warehouses in your workspaces. Each row is a snapshot of the SQL warehouse properties at that moment. A new snapshot is created when the properties change.

The warehouses system table is located at `system.compute.warehouses`.

For example queries that can track SQL warehouse activity, see [Example queries for monitoring SQL warehouse activity](<../18_Compute/queries.md>).

## Warehouses table schema

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `warehouse_id` | string | The ID of the SQL warehouse. | `123456789012345` |
| `workspace_id` | string | The ID of the workspace where the warehouse is deployed. | `123456789012345` |
| `account_id` | string | The ID of the Azure Databricks account. | `7af234db-66d7-4db3-bbf0-956098224879` |
| `warehouse_name` | string | The name of the SQL warehouse. | `My Serverless Warehouse` |
| `warehouse_type` | string | The type of SQL warehouse. Possible values are `CLASSIC`, `PRO`, and `SERVERLESS`. | `SERVERLESS` |
| `warehouse_channel` | string | The channel of the SQL warehouse. Possible values are `CURRENT` and `PREVIEW`. | `CURRENT` |
| `warehouse_size` | string | The cluster size of the SQL warehouse. Possible values are `2X_SMALL`, `X_SMALL`, `SMALL`, `MEDIUM`, `LARGE`, `X_LARGE`, `2X_LARGE`, `3X_LARGE`, `4X_LARGE`, and `5X_LARGE` [(1)](#1). | `MEDIUM` |
| `min_clusters` | int | The minimum number of clusters permitted. | `1` |
| `max_clusters` | int | The maximum number of clusters permitted. | `5` |
| `auto_stop_minutes` | int | The number of minutes before the SQL warehouse auto-stops due to inactivity. | `35` |
| `tags` | map | Tags for the SQL warehouse. | `{"budget":"research"}` |
| `change_time` | timestamp | Timestamp of change to the SQL warehouse definition. | `2023-07-20T19:13:09.504Z` |
| `delete_time` | timestamp | Timestamp of when the SQL warehouse was deleted. The value is `null` if the SQL warehouse is not deleted. | `2023-07-20T19:13:09.504Z` |

**(1)** The `5X_LARGE` size is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) for pro and serverless SQL warehouses. See [SQL warehouse sizing, scaling, and queuing behavior](<../18_Compute/warehouse_behavior.md>).

## Sample queries

The following sample queries are templates. Plug in whatever values make sense for your organization. You can also add alerts to these queries to help you stay informed about changes to your warehouses. See [Create an alert](<../09_Data_warehousing/create.md#create-alert>).

Use the following sample queries to gain insight into warehouse behavior:

### Identify the settings for all active warehouses

This query identifies the settings for all warehouses that are currently active.

```sql
SELECT
    warehouse_id,
    warehouse_name,
    warehouse_type,
    warehouse_channel,
    warehouse_size,
    min_clusters,
    max_clusters,
    auto_stop_minutes,
    tags,
    change_time,
    delete_time
FROM
    system.compute.warehouses
QUALIFY
    ROW_NUMBER() OVER (PARTITION BY warehouse_id ORDER BY change_time DESC) = 1
    and delete_time is null;
```

### Which warehouses were created this week?

This query identifies the warehouses that were created in the last seven days.

```sql
SELECT
    warehouse_id,
    warehouse_name,
    warehouse_type,
    warehouse_channel,
    warehouse_size,
    min_clusters,
    max_clusters,
    auto_stop_minutes,
    tags,
    change_time as datetime_created,
    delete_time
FROM
    system.compute.warehouses
QUALIFY
    ROW_NUMBER() OVER (PARTITION BY warehouse_id ORDER BY change_time ASC) = 1
    and change_time >= DATE_TRUNC('day', CURRENT_DATE) - INTERVAL 7 days
    and delete_time is null;
```
