---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/materialized_features/05_Permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialize Feature Views - Permissions

[← On-demand features and materialization](<04_On_demand_features_and_materializa.md>) · [API data structures →](<06_API_data_structures.md>) · section 5/8 of [Materialize Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Materialize Databricks Feature Views to offline Delta tables or online stores so they can be reused for model training, batch scoring, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Materialization requires privileges on the feature and on the source and destination resources. For full Unity Catalog privilege descriptions, see [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).

- **Materializing a feature requires `MANAGE`.** Calling `materialize_features` creates and manages the backing Lakeflow pipelines and Unity Catalog tables, so it is a management operation. You must have `MANAGE` on the feature, along with `READ FEATURE` to read the feature definition being materialized.
- **Deleting a materialized feature is restricted to its creator.** Only the user who created a materialized feature can delete it with `delete_materialized_feature`. This restriction is independent of Unity Catalog privileges: `MANAGE` on the feature or its parent schema does not let another user delete it.
- **Reading source data requires `SELECT`.** For a feature that uses a Delta table source, you must have `SELECT` on the source table. For a feature that uses a Stream source, you must have `SELECT` on the Stream's ingestion table.

  For other permissions required by a Stream's authentication configuration, see  [Kafka authentication](<../streams/02_Apache_Kafka.md#kafka-authentication>).
- **Creating destination tables requires `CREATE TABLE`.** You must have `CREATE TABLE` on every schema specified by `OfflineStoreConfig` or `OnlineStoreConfig`. Offline and online destinations can be in different schemas or catalogs, and materialization requires privileges on each destination.
- **Materializing to an online store requires `CAN USE`.** You must have `CAN USE` on the Lakebase instance or project used by the online store. For information about Lakebase permissions, see [Grant project permissions](<../../08_Lakebase_Postgres/manage_project_permissions/_index.md>).
- **Listing materialized features requires `READ FEATURE` on the parent feature.** To use `list_materialized_features`, you must have [`READ FEATURE`](<../../27_Unity_Catalog/privileges_reference/_index.md>) on the feature that was materialized.
- **Reading materialized data requires `SELECT`.** You must have [`SELECT`](<../../27_Unity_Catalog/privileges_reference/_index.md>) on each offline or online output table that you access. `READ FEATURE` on the parent feature does not grant access to these tables.

For every Unity Catalog resource involved in materialization, you also need `USE CATALOG` on its parent catalog and `USE SCHEMA` on its parent schema. This requirement applies to the feature, each source or Stream ingestion table, and each configured destination. `READ FEATURE` and `MANAGE` granted on a schema or catalog apply to all current and future features it contains.
