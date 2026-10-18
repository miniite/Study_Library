---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/online_feature_store/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Online Feature Stores - Limitations

[← Publish a feature table to an online store](<04_Publish_a_feature_table_to_an_onli.md>) · [Troubleshooting →](<06_Troubleshooting.md>) · section 5/6 of [Databricks Online Feature Stores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Databricks Online Feature Stores, powered by Databricks Lakebase, serve feature data to real-time applications and model serving endpoints with low latency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **An online table's catalog name must match its underlying database name.** Online feature serving requires an online table's Unity Catalog catalog name to equal its underlying Lakebase (Postgres) database name; if they differ, the model serving endpoint fails to deploy. Publishing or materializing through the feature engineering APIs (`publish_table`, `materialize_features`) creates a matching catalog by default. A mismatch arises only when you target a catalog that was registered against a differently-named database (for example, a foreign catalog or a managed online catalog created with a custom database name). Online feature serving doesn't support this.
- Specifying a specific online table is not supported. When a feature table is published to multiple online tables, model serving and feature serving endpoints always resolve to the oldest online table based on the creation timestamp.
- An online feature store supports up to 3 read replicas (4 compute instances total, including the primary). Read replicas offload read traffic from the primary and provide high availability by taking over if the primary fails.
- The following parameters are not supported when publishing to a Databricks online feature store: `filter_condition`, `checkpoint_location`, `mode`, `trigger`, and `features`.
- Only feature tables in Unity Catalog are supported.
- Lakebase scale-to-zero is not supported.
- Feature Serving and Model Serving endpoints that look up features from multiple online feature stores continue working if they already exist, but you cannot create new endpoints like this on Lakebase Autoscaling instances.
- Autoscaling instances created using the projects API or the UI do not use the following fields: `creator`, `read_replica_count`, and `capacity`.
- You cannot update an Autoscaling instance that was created using the projects API or the UI.
- Customer-managed keys (CMK) apply only to online feature stores created after CMK became available in the region. See [Encryption with customer-managed keys](#cmk).
