---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/sync_tables/01_What_are_synced_tables_How_it_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data with synced tables - What are synced tables? + How it works

[← overview](<_index.md>) · [Create a synced table →](<02_Create_a_synced_table.md>) · section 1/8 of [Serve lakehouse data with synced tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Serve lakehouse data through Lakebase for operational analytics and real-time applications
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What are synced tables?

Synced tables let you serve analytics-grade data from Unity Catalog through Lakebase Postgres, making it available to applications that need low-latency queries and full ACID transactions. They bridge the gap between analytical storage and operational systems by keeping your data ready to serve in real-time applications.

## Supported sources

Synced tables support the following Unity Catalog source types:

- Managed and external Delta tables
- Managed and external Iceberg tables
- Views and materialized views

Databricks **synced tables** create a managed copy of your Unity Catalog data in Lakebase. When you create a synced table, you get:

1. A synced table in Unity Catalog that references the sync pipeline
2. **A Postgres table in Lakebase** (read-only, queryable by your applications)

![Diagram showing the three-table relationship in synced tables](<../../_media/reverse_etl_three_table_flow_b647f3_c0eac1.png>)

For example, you can sync gold tables, engineered features, or ML outputs from `analytics.gold.user_profiles` into a new synced table `analytics.gold.user_profiles_synced`. In Postgres, the Unity Catalog schema name becomes the Postgres schema name, so this appears as `gold.user_profiles_synced`:

```sql
SELECT * FROM gold.user_profiles_synced WHERE user_id = 12345;
```

Applications connect with standard Postgres drivers and query the synced data alongside their own operational state.

Sync pipelines use managed Lakeflow pipelines to continuously update both the Unity Catalog synced table and the Postgres table with changes from the source table. Each sync can use up to 16 connections to your Lakebase database.

Lakebase Postgres supports up to 1,000 concurrent connections with transactional guarantees, so applications can read enriched data while also handling inserts, updates, and deletes in the same database.

Warning

While it's possible to modify a synced table directly in Postgres, Azure Databricks strictly recommends running only read queries to protect data integrity with the source. For supported operations on synced tables, see [Operations allowed on synced tables in Postgres](#synced-table-postgres-ops).

### Accelerated sync with LTAP Direct Writes

LTAP Direct Writes is a beta capability of the [LTAP architecture](<../ltap_overview/_index.md>) that speeds up large loads. It's off by default and you opt in per synced table by selecting **LTAP Direct Writes** under **Synchronization settings** in the **Create synced table** dialog. When enabled, it writes data directly into the storage layer backing your Lakebase branch instead of routing the bulk write through the live compute endpoint, so loads finish faster and don't add query load to the endpoint while they run.

What LTAP Direct Writes accelerates depends on the sync mode:

- **All modes**: The initial load. Every synced table starts by loading a full copy of the source, and that first load uses LTAP Direct Writes.
- **Snapshot**: Every subsequent sync, because **Snapshot** mode runs a full refresh each time.
- **Triggered** and **Continuous**: The initial load only. Later updates are applied incrementally through Change Data Feed, not as bulk loads.

Note

LTAP Direct Writes is supported on Lakebase projects running Postgres 16, 17, or 18. You select it when you create a synced table, so you can't add it to an existing synced table. To use LTAP Direct Writes with an existing synced table, delete the synced table and create a new one.

### Sync modes

Choose the right sync mode based on your application needs:

| Mode | Description | When to use | Performance |
| --- | --- | --- | --- |
| **Snapshot** | One-time copy of all data | Source changes >10% of rows per cycle | 10x more efficient if modifying >10% of source data |
| **Triggered** | Scheduled updates that run on demand or at intervals | Source rows change on a known cadence. Inserts, updates, and deletes are propagated each refresh. | Good cost/lag balance. Expensive if run <5min intervals |
| **Continuous** | Real-time streaming with seconds of latency | Changes must appear in Lakebase in near real time | Lowest lag, highest cost. Minimum 15-second intervals |

In the **Create synced table** dialog, **Snapshot** and **Triggered** are both **On-demand** sync modes, available under **Advanced settings**, while **Continuous** is a separate mode.

The source requirement depends on the sync mode:

- **Snapshot** copies all data on each sync, so the source only needs to support `SELECT *`.
- **Triggered** and **Continuous** apply row-level changes incrementally, so the source must provide a change data feed. Enable write-time [change data feed](<../../21_Tables/change_data_feed/_index.md>) on the source, or use Automatic change data feed. If a Triggered or Continuous source has no change data feed, the UI shows a warning with the exact `ALTER TABLE` command to run.

[Automatic change data feed](<../../21_Tables/change_data_feed/01_Automatic_change_data_feed.md#automatic-change-data-feed>) computes row-level changes at read time instead of requiring write-time change data feed on the source. This lets more source types, including **Apache Iceberg** tables, sync in **Triggered** or **Continuous** mode. For the source types that automatic change data feed supports, see the [automatic change data feed](<../../21_Tables/change_data_feed/01_Automatic_change_data_feed.md#automatic-change-data-feed>) documentation.

## Example use cases

You can use synced tables for data-serving use cases like:

- Personalization engines that serve fresh user profiles to Databricks Apps
- Applications that serve model predictions or feature values computed in the lakehouse
- Customer-facing dashboards that serve KPIs in real time
- Fraud detection services that serve risk scores for immediate action
- Support tools that serve enriched customer records from lakehouse data
