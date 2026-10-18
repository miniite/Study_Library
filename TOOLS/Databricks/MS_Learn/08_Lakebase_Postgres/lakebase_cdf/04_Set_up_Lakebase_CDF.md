---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_cdf/04_Set_up_Lakebase_CDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Change Data Feed - Set up Lakebase CDF

[← Requirements](<03_Requirements.md>) · [Add a table to a running feed →](<05_Add_a_table_to_a_running_feed.md>) · section 4/9 of [Lakebase Change Data Feed](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Store row-level changes from your Lakebase Postgres tables as Unity Catalog managed Delta tables with Lakebase Change Data Feed (CDF)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To get started, set replica identity full on the tables you want in the feed (Step 1), then start CDF in the Lakebase app (Step 2). Your data appears as `lb_<table_name>_history` Delta tables in the Unity Catalog catalog and schema you choose.

Note

You can start CDF from the Lakebase UI or with the API. To manage a feed programmatically, use the CDF operations in the [Postgres REST API](https://docs.databricks.com/api/postgres/v1/postgres) and Databricks SDKs to create a feed, check its status, disable it, or delete a configuration. See [Change Data Feed](<../api_usage/_index.md>) in the Lakebase API guide.

### Step 1: Set replica identity full

For a Lakebase table to participate in CDF, it must have `REPLICA IDENTITY FULL` set. By default Postgres logs only the primary key when a row is updated or deleted. Setting full identity tells Postgres to record both the before-and-after row state in the write-ahead log, which CDF needs to build a complete change history.

You can run these commands in the [Lakebase SQL Editor](<../sql_editor.md>) or any Postgres client.

#### Single table

```sql
ALTER TABLE <table_name> REPLICA IDENTITY FULL;
```

#### All existing tables in a schema

To set replica identity on every existing table in a schema (`public` in this example), run:

```sql
DO $$
DECLARE r record;
BEGIN
  FOR r IN
    SELECT table_schema, table_name
    FROM information_schema.tables
    WHERE table_schema = 'public'
      AND table_type = 'BASE TABLE'
  LOOP
    EXECUTE format(
      'ALTER TABLE %I.%I REPLICA IDENTITY FULL;',
      r.table_schema, r.table_name
    );
  END LOOP;
END $$;
```

#### Auto-apply to future tables

To make every newly-created table automatically receive `REPLICA IDENTITY FULL`, install a [Postgres event trigger](https://www.postgresql.org/docs/current/event-triggers.html). It runs after every `CREATE TABLE` and sets the identity on the new table:

```sql
CREATE OR REPLACE FUNCTION public.set_full_replica_identity()
RETURNS event_trigger
LANGUAGE plpgsql
AS $$
DECLARE
  obj record;
BEGIN
  FOR obj IN
    SELECT * FROM pg_event_trigger_ddl_commands()
    WHERE command_tag = 'CREATE TABLE'
  LOOP
    EXECUTE format(
      'ALTER TABLE %s REPLICA IDENTITY FULL;',
      obj.object_identity
    );
  END LOOP;
END $$;

CREATE EVENT TRIGGER set_full_replica_identity_on_create
ON ddl_command_end
WHEN TAG IN ('CREATE TABLE')
EXECUTE FUNCTION public.set_full_replica_identity();
```

Combine the event trigger with the loop in the previous tab to cover both existing and future tables in one setup.

Check which tables have replica identity set

To see which tables in a schema have replica identity configured, run:

```sql
SELECT n.nspname AS table_schema,
       c.relname AS table_name,
       CASE c.relreplident
         WHEN 'd' THEN 'default'
         WHEN 'n' THEN 'nothing'
         WHEN 'f' THEN 'full'
         WHEN 'i' THEN 'index'
       END AS replica_identity
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind = 'r'
  AND n.nspname = 'public'
ORDER BY n.nspname, c.relname;
```

Only rows with `replica_identity = 'full'` are ready for CDF.

**API:** `REPLICA IDENTITY FULL` is standard Postgres DDL. See the [PostgreSQL `ALTER TABLE` reference](https://www.postgresql.org/docs/current/sql-altertable.html).

### Step 2: Start the change data feed

Lakebase CDF is configured at the schema level. After the feed starts, every current and future table in the source schema is included. To add a table later, see [Add a table to a running feed](#add-a-table).

1. In your Azure Databricks workspace, open **Lakebase Postgres** from the app switcher (top right).
2. Select your Lakebase project and the branch you want to use (for example, **production** or **main**).
3. Open **Branch overview** by clicking the branch name in the top breadcrumb, then click the **Lakebase CDF** tab.
4. Click **Start**.
5. In the configuration dialog:
   - **Database:** Select the source Postgres database. You can choose any database in the project, and you must select one even if the project has only one database.
   - **Schema:** Select the source Postgres schema.
   - **To Catalog:** Select the destination Unity Catalog catalog.
   - **Schema:** Select the destination Unity Catalog schema.
6. Click **Start** to begin the feed.

![Branch overview with Lakebase CDF tab showing Start and schema configuration.](<../../_media/lakebase_cdf_tab_1bc895_9bea7c.png>)

Tables appear in the destination as `lb_<table_name>_history`. To find them, open **Catalog** in the sidebar, navigate to the destination catalog and schema, and open the **Tables** tab.

The **Lakebase CDF** tab has two sub-tabs, both for monitoring only (you cannot enable or disable CDF for an individual table here, because the feed is always scoped to the whole schema):

![Sub-tabs show the mapping and per-table progress.](<../../_media/lakehouse_sync_sub_tabs_e7071c_282d94.png>)

- **Schemas:** Lists each source schema, its destination catalog and schema in Unity Catalog, and a status.
- **Tables:** Lists each source table, its destination `lb_<table_name>_history` table, status (`Streaming` or `Snapshotting`), **Committed LSN** (how far the feed has written to Delta, shown as `-` while still in initial snapshot), and **Last update** (last time the table received changes).

You can also inspect feed state from Postgres by running this in the [Lakebase SQL Editor](<../sql_editor.md>):

```sql
SELECT * FROM wal2delta.tables;
```

The result includes `table_oid`, `status` (`STREAMING` or `SNAPSHOTTING`), `committed_lsn`, and `last_write_time` per table.

Important

**What is wal2delta?** Lakebase CDF is powered by the **wal2delta** Postgres extension, which runs inside the Lakebase compute. It uses logical decoding to capture write-ahead log (WAL) changes and writes them to Delta tables in Unity Catalog.

**API:** To retrieve the feed configuration and per-table status programmatically, see [Change Data Feed](<../api_usage/_index.md>) in the Lakebase API guide.
