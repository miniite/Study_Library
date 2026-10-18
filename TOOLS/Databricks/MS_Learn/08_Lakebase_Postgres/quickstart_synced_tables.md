---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/quickstart_synced_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/quickstart-synced-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/quickstart-synced-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Sync a Unity Catalog table into Lakebase Postgres for low-latency reads, then join lakehouse analytics with operational data in one Postgres query.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/quickstart-synced-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/quickstart-synced-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sync a Unity Catalog table into Postgres and query it alongside your operational data.

**Steps:** ① [Create analytics data](#step-1-create-analytics-data-in-unity-catalog) → ② [Sync to Lakebase](#step-2-sync-the-table-to-lakebase) → ③ [Find your data in Postgres](#step-3-find-your-data-in-postgres) → ④ [Query across both worlds](#step-4-query-across-both-worlds)

Note

This is a quickstart. For complete documentation, see [Sync tables](<sync_tables/_index.md>).

## Prerequisites

- Make sure you completed [Get a Postgres database](<get_started.md>). You need a Lakebase project with sample data.
- A SQL warehouse or notebook for Unity Catalog queries.
- **USE\_SCHEMA** and **CREATE\_TABLE** on the schema where you'll create the synced table.

## Step 1: Create analytics data in Unity Catalog

Imagine your data team has built user segmentation scores in the lakehouse. In production, this is a gold table, ML output, or enriched dataset. For this guide, create a small sample.

In a SQL warehouse or notebook, run:

```sql
CREATE TABLE main.default.user_segments AS
SELECT * FROM (VALUES
  (1, 'power_user', 0.92),
  (2, 'casual', 0.35),
  (3, 'power_user', 0.88)
) AS segments(user_id, segment, engagement_score);
```

Notice the `user_id` values match the `id` column in your `playing_with_lakebase` table from get-started. That's intentional. You join them in Step 4.

Learn more: [Supported source types](<sync_tables/_index.md>)

## Step 2: Sync the table to Lakebase

In your Azure Databricks workspace, go to **Catalog** in the sidebar. Select your `user_segments` table to open its details page, then click **Create** > **Synced table**.

In the **Create synced table** dialog, choose your Lakebase project's `databricks_postgres` database as the target and **Snapshot** as the sync mode. Snapshot copies the data once, which is the simplest option for getting started.

The sync runs automatically. When it completes, a new read-only table appears in your Lakebase database. The schema name from Unity Catalog becomes the Postgres schema name, and the table name gets a `_synced` suffix: `default.user_segments_synced`.

Learn more: [Create a synced table (full procedure)](<sync_tables/02_Create_a_synced_table.md#create-a-synced-table>) | [Sync modes](<sync_tables/_index.md>)

## Step 3: Find your data in Postgres

Switch to the Lakebase SQL Editor. The analytics data from Unity Catalog is now queryable with standard Postgres SQL. Look for user `1`:

```sql
SELECT * FROM "default".user_segments_synced WHERE user_id = 1;
```

Note

`default` must be quoted because it is a PostgreSQL reserved keyword. The synced table schema inherits the Unity Catalog schema name, so if your schema is named `default`, you must always quote it in queries.

You should see user `1` with segment `power_user` and an engagement score of `0.92`. This is the same row you created in Unity Catalog, now available in Postgres with low-latency reads.

Learn more: [Data type mapping](<sync_tables/_index.md>)

## Step 4: Query across both worlds

Here's the payoff. Your `playing_with_lakebase` table has operational data. Your `user_segments_synced` table has lakehouse analytics. Join them:

```sql
SELECT
  p.id,
  p.name,
  p.value,
  s.segment,
  s.engagement_score
FROM playing_with_lakebase p
JOIN "default".user_segments_synced s ON p.id = s.user_id;
```

Your application can now serve enriched data. A single Postgres query combines what the app knows (names, values) with what the lakehouse computed (segments, scores). No API calls to the lakehouse, no sync scripts, no latency penalty.

Learn more: [Capacity planning](<sync_tables/_index.md>)

## Next steps

- **Keep data fresh:** Configure [Triggered or Continuous sync modes](<sync_tables/_index.md>) for ongoing updates.
- **Build an app:** Use synced data in a [Databricks app](<databricks_apps.md>) or [external application](<build_applications.md>).
- **Explore Lakebase:** [Core concepts](<core_concepts.md>) | [Lakebase](<projects.md>)
