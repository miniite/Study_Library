---
id: "TOOLS/Databricks/MS_Learn/25_Administration/replication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/replication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Replication system table reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/replication)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the replication.states system table, which tracks managed disaster recovery replication status for the failover groups in your account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/replication](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/replication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Managed DR is gated. Apply for access through your Azure Databricks account team. Azure Databricks enables managed DR on your account after you are accepted.

This page provides a reference for the `states` table in the `replication` system schema, which tracks the replication status of Azure Databricks [managed disaster recovery (DR)](<managed_disaster_recovery/_index.md>). Each row is a status event for a failover group, emitted periodically and whenever the failover group changes. Use this table to monitor the current and historical replication status of your failover groups, including replication lag and any errors that are blocking replication of at least one asset.

**Table path**: `system.replication.states`

## How to read replication status

Status events are emitted at a regular interval. Each event reports the failover group's aggregate state, the current lag, and any errors that are blocking replication of at least one asset. It does not list which individual objects replicated successfully.

When `replication_lag_ms` is not `null`, everything that is not covered by an error in that event has been replicated up to that lag. Other in-scope assets continue to replicate and remain current to the lag, even when the `errors` array is not empty. During `INITIAL_REPLICATION`, before all in-scope assets have been replicated once, `replication_lag_ms` can be `null`: the event can still list blocking errors, but it does not yet measure completeness.

Asset types that managed DR does not support at all do not appear in the table, neither as a success nor as an error. Their absence does not mean they replicated. See [Limitations](<managed_disaster_recovery/10_Limitations.md#limitations>). In-scope assets that use an unsupported feature, such as row filters, column masks, or attribute-based access control (ABAC), appear in the table as failures.

To confirm that a specific asset exists in the secondary, inspect the object there. Because secondary in-scope catalogs are read-only, Azure Databricks recommends a separate read-only monitor workspace in the secondary region. See [Set up replication](<managed_disaster_recovery/_index.md>).

## States table schema reference

The `states` table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `event_id` | string | Unique identifier for the status event. | `ca886134-876c-4671-a38b-332edf48c602` |
| `event_time` | timestamp | Timestamp of when the event was emitted. | `2024-01-05T00:00:00.000+00:00` |
| `account_id` | string | ID of the account that the failover group belongs to. | `ca886134-876c-4671-a38b-332edf48c602` |
| `failover_group_name` | string | Fully qualified name of the failover group. | `accounts/account1/failover-group/group1` |
| `replication_state` | string | State of the replication when the event was emitted. Possible values are `INITIAL_REPLICATION`, `ACTIVE`, `CREATED`, `UPDATED`, `DELETED`, `FAILOVER_STARTED`, `FAILOVER_FINISHED`, and `FAILOVER_ABORTED`. | `ACTIVE` |
| `errors` | array | When `replication_state` is `INITIAL_REPLICATION` or `ACTIVE`, an aggregated list of the errors that are blocking replication of at least one asset, including how many assets each error affects. See [Errors reference](#errors). | See [Errors reference](#errors) |
| `replication_lag_ms` | long | Milliseconds since the last successful replication of all in-scope assets when the event was emitted. A `null` value indicates that at least one asset has never been replicated from the source to the replica. A rising value means DR is unable to replicate at least one in-scope asset, but changes to other in-scope assets continue to be replicated. | `2323` |
| `effective_primary_region` | string | The primary region of the failover group at the time the event was emitted. | `us-west-2` |
| `managed_assets` | struct | The assets managed by the failover group when the event was emitted. See [Managed assets reference](#managed-assets). | See [Managed assets reference](#managed-assets) |

## Errors reference

The `errors` column contains an array of the errors that are blocking replication. Each element of the array is a struct with the following fields:

| Field name | Data type | Description |
| --- | --- | --- |
| `error` | struct | Details about the error. Contains `error_class` (string), a class name for the error; `parameters` (map), key-value parameters with details about the error; and `message` (string), a human-readable error message. |
| `affected_assets_counts` | array | One entry per affected asset type. Each entry contains `asset_type` (string), the type of the affected asset, and `failing_count` (long), the number of assets of that type that the error affects. |

## Managed assets reference

The `managed_assets` column is a struct that describes the assets managed by the failover group when the event was emitted. It contains the following fields:

| Field name | Data type | Description |
| --- | --- | --- |
| `metastore_ids` | array | The IDs of the metastores managed by the failover group. |
| `workspace_sets` | array | The workspace sets managed by the failover group. Each entry contains `name` (string) and `workspace_ids` (array). |
| `catalogs` | array | The catalogs managed by the failover group. Each entry contains `name` (string). |

## Considerations when reading the table

Take note of the following when you analyze the `states` table:

- Data can take up to 3 hours to populate after an event occurs.
- The table contains events for all failover groups in the Azure Databricks account.

## Example queries

The following query returns the most recent replication status for a given failover group, including its current `replication_state`, replication lag, and any blocking errors:

```sql
SELECT
  event_time,
  replication_state,
  replication_lag_ms,
  errors
FROM system.replication.states
WHERE failover_group_name = :failover_group_name
ORDER BY event_time DESC
LIMIT 1
```

The following query returns the distribution of replication lag for a given failover group:

```sql
SELECT histogram_numeric(replication_lag_ms, 20) AS replication_lag_distribution
FROM system.replication.states
WHERE failover_group_name = :failover_group_name
```
