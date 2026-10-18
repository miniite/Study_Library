---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/online_feature_store/06_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Online Feature Stores - Troubleshooting

[← Limitations](<05_Limitations.md>) · [overview ↑](<_index.md>) · section 6/6 of [Databricks Online Feature Stores](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Databricks Online Feature Stores, powered by Databricks Lakebase, serve feature data to real-time applications and model serving endpoints with low latency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Error message: `Skipping publishing to online table '...' because the feature sync pipeline is already running.`**

This error occurs if multiple notebooks or jobs try to publish to an online table at the same time. Only a single sync operation is allowed per online table at a time to prevent data conflicts.

Databricks recommends designing your workflows to use a single `publish_table` command, for example a single task at the end of a job. If your workflows cannot be coordinated in this way, use `get_status()` to wait until other publish commands have finished syncing before triggering a new publish.

**Error message: `KeyError: 'OAUTH_TOKEN'` or `password authentication failed` when an endpoint looks up features**

A Feature Serving or Model Serving endpoint fails feature lookups with these errors after its online table was deleted and recreated. Recreating the table, even with the same name, creates a new Unity Catalog securable, so the endpoint's service principal loses the `SELECT` grant it was given when the endpoint was built. The endpoint can still report **Ready** and the sync pipeline can still show successful runs. For why this happens and how to recover, see [Update dependencies of a live Feature Serving endpoint](<../feature_function_serving/_index.md>).

## Example notebook

The following notebook shows an example of how to set up and access a Databricks Online Feature Store using Databricks Lakebase.

#### Online feature store with Lakebase notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-online-example-lakebase.html)

## Additional resources

- Learn more about [**Feature Engineering in Databricks**](<../feature_store/_index.md>).
- Explore data governances and lineage in [**Unity Catalog**](<../../27_Unity_Catalog/unity_catalog.md>).

- Understand [**Lakebase**](<../../08_Lakebase_Postgres/instances.md>) architecture and capabilities.
