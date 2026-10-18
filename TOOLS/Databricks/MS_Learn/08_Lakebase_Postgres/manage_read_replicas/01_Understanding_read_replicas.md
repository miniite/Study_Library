---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_read_replicas/01_Understanding_read_replicas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-read-replicas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage read replicas - Understanding read replicas

[← overview](<_index.md>) · [Create and manage read replicas →](<02_Create_and_manage_read_replicas.md>) · section 1/3 of [Manage read replicas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to create and manage read replicas in Lakebase Postgres projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-read-replicas](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-read-replicas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Read replicas enable you to create one or more read-only computes for any branch in your project. You can configure the compute size allocated to each replica, and both autoscaling and scale-to-zero features are supported, providing you with control over read replica compute usage.

The steps for creating, configuring, and connecting to a read replica are the same regardless of your use case.

In the API and SDKs, a read replica is an endpoint with its `endpoint_type` set to `ENDPOINT_TYPE_READ_ONLY`.

### Region support

Lakebase supports creating read replicas **in the same region** as your project. Cross-region read replicas are not supported.

### Compute setting synchronization

For Lakebase read replicas, certain Postgres settings should not have lower values than your primary read-write compute. For this reason, the following settings on read replica computes are synchronized with the settings on the primary read-write compute when the read replica compute is started:

- `max_connections`
- `max_prepared_transactions`
- `max_locks_per_transaction`
- `max_wal_senders`
- `max_worker_processes`

No user action is required. The settings are synchronized automatically when you create a read replica. However, if you change the compute size configuration on the primary read-write compute, you need to restart your read replica computes to ensure that settings remain synchronized. See [Troubleshoot replication delay](#troubleshoot) for more information.
