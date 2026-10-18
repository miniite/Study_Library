---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/materialized_features/07_Background_resource_cleanup"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialize Feature Views - Background resource cleanup

[← API data structures](<06_API_data_structures.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [Materialize Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Materialize Databricks Feature Views to offline Delta tables or online stores so they can be reused for model training, batch scoring, and online serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/materialized-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you delete a materialized feature, Databricks removes the feature metadata immediately. The associated infrastructure (tables, pipelines, and jobs) is cleaned up asynchronously by a background process.

Because multiple materialized features can share the same tables and pipelines, these shared resources are not removed until every materialized feature that references them has been deleted. When the last materialized feature sharing a set of tables is deleted, the background process automatically deletes the following resources:

- The offline Delta tables containing the materialized feature data
- The online tables, if the features were materialized to an online store
- The materialization pipeline
- The orchestration job

This background process uses a Databricks-managed system service principal to perform these cleanup actions on your behalf, including deleting tables, pipelines, and jobs in your workspace. No action is required from you. The cleanup is fully managed by the feature store.

Note

There might be a short delay between deleting the last materialized feature in a group and the removal of the associated tables and other resources.

## View materialization status

To view the materialization status of your Feature Views in the Databricks UI and debug materialization errors, see [Explore Feature Views in Unity Catalog](<../explore_feature_views.md>).
