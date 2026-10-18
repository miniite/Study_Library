---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_views_api_reference/01_Access_control"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Views API reference - Access control

[← overview](<_index.md>) · [Feature View API - `Feature` constructor and `register_feature()` →](<02_Feature_View_API_Feature_construct.md>) · section 1/19 of [Feature Views API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/19)** - API reference for the Databricks Feature View APIs: Feature, create\_feature, materialize\_features, time windows, data sources, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-views-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Features are governable Unity Catalog objects. Access to a feature is controlled by the `CREATE FEATURE`, `READ FEATURE`, and `MANAGE` Unity Catalog privileges. For full descriptions, see [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).

- **`CREATE FEATURE`**: Required to create a feature in a schema. `create_feature` and `register_feature` require `CREATE FEATURE` on the parent schema. Following the principle of least privilege, grant `CREATE FEATURE` at the schema level; you can also grant it on a catalog to allow creating features in any schema in that catalog.
- **`READ FEATURE`**: Required to read feature metadata. `get_feature`, `create_training_set`, and `list_materialized_features` require `READ FEATURE` on the feature. This privilege does not grant access to feature data in source or materialized output tables. To read that data for training or serving, you must also have `SELECT` on the applicable tables. `READ FEATURE` granted on a schema or catalog applies to all current and future features it contains.
- **`MANAGE`**: Required to manage a feature's lifecycle and grants. Deleting a feature with `delete_feature`, and materializing a feature with `materialize_features`, require `MANAGE` on the feature. Deleting a materialized feature with `delete_materialized_feature` is not governed by `MANAGE`: only the creator of the materialized feature can delete it.

All feature operations also require `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema. For how `MANAGE` and `READ FEATURE` apply to materialization, see [Permissions](<../materialized_features/05_Permissions.md#permissions>).
