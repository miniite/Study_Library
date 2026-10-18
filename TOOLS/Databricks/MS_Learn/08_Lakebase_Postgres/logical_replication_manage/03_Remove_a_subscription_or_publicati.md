---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/logical_replication_manage/03_Remove_a_subscription_or_publicati"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage and monitor logical replication - Remove a subscription or publication

[← Replication slots and storage](<02_Replication_slots_and_storage.md>) · [Troubleshooting →](<04_Troubleshooting.md>) · section 3/4 of [Manage and monitor logical replication](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Monitor logical replication in Lakebase, manage replication slots, and troubleshoot subscriptions, WAL growth, and scale to zero.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication-manage](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Drop a subscription on the subscriber when you no longer need it. When the publisher is reachable, dropping the subscription disconnects from the publisher and removes the replication slot on the publisher. Replicated data remains in the subscriber database.

```sql
DROP SUBSCRIPTION my_subscription;
```

If the publisher is unreachable, `DROP SUBSCRIPTION` does not complete because it cannot connect to remove the remote slot. Disassociate the slot first, then drop the subscription:

```sql
ALTER SUBSCRIPTION my_subscription DISABLE;
ALTER SUBSCRIPTION my_subscription SET (slot_name = NONE);
DROP SUBSCRIPTION my_subscription;
```

In this case the replication slot remains on the publisher and continues to retain WAL. Remove it on the publisher to release the WAL:

```sql
SELECT pg_catalog.pg_drop_replication_slot('<slot_name>');
```

Drop a publication on the publisher:

```sql
DROP PUBLICATION my_publication;
```
