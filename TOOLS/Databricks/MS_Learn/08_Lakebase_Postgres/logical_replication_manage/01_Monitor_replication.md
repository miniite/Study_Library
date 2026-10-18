---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/logical_replication_manage/01_Monitor_replication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage and monitor logical replication - Monitor replication

[← overview](<_index.md>) · [Replication slots and storage →](<02_Replication_slots_and_storage.md>) · section 1/4 of [Manage and monitor logical replication](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Monitor logical replication in Lakebase, manage replication slots, and troubleshoot subscriptions, WAL growth, and scale to zero.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication-manage](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Any Postgres role can query the replication catalogs on this page, with two exceptions. The `subconninfo` column of `pg_subscription` can contain the connection password and is restricted, so select specific columns instead of using `SELECT *`. In `pg_stat_replication`, most columns are hidden unless your role has `pg_read_all_stats`, which members of `databricks_superuser` have.

On a subscriber, confirm the subscription exists and is enabled:

```sql
SELECT subname, subenabled FROM pg_catalog.pg_subscription;
```

On a publisher, confirm the publication exists:

```sql
SELECT pubname FROM pg_catalog.pg_publication;
```

Check the per-table sync status on the subscriber. When every table reads `Ready (fully live)`, the initial copy is done and the subscription is streaming:

```sql
SELECT
    srrelid::regclass AS table_name,
    CASE srsubstate
        WHEN 'i' THEN 'Initializing'
        WHEN 'd' THEN 'Data copying (in progress)'
        WHEN 's' THEN 'Synchronized (catching up)'
        WHEN 'r' THEN 'Ready (fully live)'
    END AS sync_status
FROM pg_catalog.pg_subscription_rel;
```

Check subscription status and lag:

```sql
SELECT subname, received_lsn, latest_end_lsn, last_msg_receipt_time
FROM pg_catalog.pg_stat_subscription;
```

Compare row counts on the publisher and the subscriber to confirm a table is in sync:

```sql
SELECT COUNT(*) FROM public.playing_with_lakebase;
```

On a publisher, list replication slots and how far each has advanced:

```sql
SELECT slot_name, slot_type, active, restart_lsn
FROM pg_catalog.pg_replication_slots;
```

On Lakebase, the results also include the internal physical slots `wal_proposer_slot` and `wal_retention_slot`. Lakebase manages these slots, and they are not part of logical replication.

## Logical replication and scale to zero

A Lakebase compute with an active subscriber does not scale to zero, which can increase compute usage.

Check for active subscribers:

```sql
SELECT *
FROM pg_catalog.pg_stat_replication
WHERE application_name <> 'walproposer';
```
