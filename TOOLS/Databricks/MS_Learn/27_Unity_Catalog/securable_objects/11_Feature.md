---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/11_Feature"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Feature

[← Secret](<10_Secret.md>) · [Storage credential →](<12_Storage_credential.md>) · section 11/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [schema](#schema), a **feature** is a securable object in Unity Catalog that represents the stored definition of a machine learning feature: its source data, its computation logic, and the time windows used to compute it. As the governed source of truth for a feature, a single definition can be reused across training, materialization, and serving, with Unity Catalog tracking lineage to its source data and the models that use it.

Defining a feature is a metadata-only operation: no feature data is computed until the feature is materialized.

For more information about features, see [Feature Views](<../../15_Machine_learning/feature_views/_index.md>).

The following table summarizes important details about features:

| Detail | Description |
| --- | --- |
| Usage privileges | To read a feature, a user must have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema ([usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>)), in addition to `READ FEATURE` on the feature. |
| Create access | To create a feature in a schema, a user must have the `CREATE FEATURE` privilege on the schema, along with `USE CATALOG` on the parent catalog and `USE SCHEMA` on the schema. |
| Read access | `READ FEATURE` grants the ability to read a feature's metadata. It does not grant access to feature data in source or materialized output tables. To read that data for model inference or training, the user must also have `SELECT` on the applicable tables. |
| Inheritance | `READ FEATURE` granted at the schema or catalog level applies to all current and future features in that schema or catalog. See [Privilege inheritance](<../permissions_concepts/_index.md>). |
