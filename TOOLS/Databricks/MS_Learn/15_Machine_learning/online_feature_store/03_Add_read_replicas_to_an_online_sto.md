---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/online_feature_store/03_Add_read_replicas_to_an_online_sto"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Online Feature Stores - Add read replicas to an online store

[← Manage online stores](<02_Manage_online_stores.md>) · [Publish a feature table to an online store →](<04_Publish_a_feature_table_to_an_onli.md>) · section 3/6 of [Databricks Online Feature Stores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Databricks Online Feature Stores, powered by Databricks Lakebase, serve feature data to real-time applications and model serving endpoints with low latency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When creating or updating an online feature store, you can add read replicas to the online store by specifying the `read_replica_count` parameter. Read traffic is automatically distributed across read replicas, reducing latency and improving performance and scalability for high-concurrency workloads.

You cannot add read replicas to a Lakebase Autoscaling project that was created using the API or the UI.

Important

Disabling high availability on an online store breaks connectivity for Feature Serving or Model Serving endpoints that read from the store. Restart the affected endpoints to restore connectivity.

To change high availability settings without disrupting connected endpoints, use a blue/green deployment:

1. Create a new online store with the target configuration.
2. Publish the feature tables to the new store.
3. Point new serving endpoints to the new store.
4. Validate the connection between the new store and the new endpoints.
5. Turn off the old endpoints and online store.

For more information about high availability and read replicas, see [Manage high availability](<../../08_Lakebase_Postgres/manage_high_availability/_index.md>) and [Manage read replicas](<../../08_Lakebase_Postgres/manage_read_replicas/_index.md>).
