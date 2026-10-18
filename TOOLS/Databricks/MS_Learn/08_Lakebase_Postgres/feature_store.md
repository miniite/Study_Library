---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/feature_store"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/feature-store"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Store and Model Serving

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/feature-store)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Lakebase as the backend for Databricks Online Feature Stores to serve low-latency feature data to ML models and real-time applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/feature-store](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/feature-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Online Feature Stores are powered by Lakebase. When you [create an online store](<../15_Machine_learning/online_feature_store/_index.md>) using the Feature Engineering client, Databricks provisions a Lakebase project as the underlying storage backend, giving you low-latency access to feature data for real-time ML inference.

## Use cases

- **Real-time model inference**: Serve the latest feature values to [model serving endpoints](<../15_Machine_learning/model_serving/_index.md>) with low latency. Models trained with Databricks Feature Engineering automatically track lineage to their features and use Unity Catalog to locate the appropriate online store at serving time.
- **Feature serving endpoints**: Serve features directly to external applications and services without a model, using Feature Serving Endpoints.
- **Recommendation systems, fraud detection, personalization**: Any application requiring consistent, high-throughput feature lookups against offline feature tables.

## How it works

Online Feature Stores sync data from offline Unity Catalog feature tables into a Lakebase project. You control how often data syncs using [publish modes](<../15_Machine_learning/online_feature_store/04_Publish_a_feature_table_to_an_onli.md#publish-modes>):

- **TRIGGERED** (default): Incremental sync on a schedule or via API.
- **CONTINUOUS**: Streaming pipeline that updates the online store as new data is written to the offline table.
- **SNAPSHOT**: One-time full copy, efficient for bulk updates.

Because the online store is a Lakebase project, it benefits from automatic compute scaling, scale to zero during inactivity, and Unity Catalog governance.

## Migration is safe and seamless

New Online Feature Stores are created as Lakebase projects automatically. Your existing Feature Store and Model Serving workloads continue working with no action required.

The `create_online_store` and `update_online_store` interfaces continue to work for online stores you manage through the Feature Engineering client, with no adjustments required. Note that `update_online_store` is not supported for Autoscaling instances created directly through the projects API or the UI. For details, see [Limitations](<../15_Machine_learning/online_feature_store/05_Limitations.md#limitations>).

Note

Feature Serving and Model Serving endpoints that look up features from multiple online feature stores continue working, but you cannot create new setups like this on Lakebase. For details, see [Limitations](<../15_Machine_learning/online_feature_store/05_Limitations.md#limitations>).

## Implementation

For full setup instructions, API reference, and notebook examples, see [Databricks Online Feature Stores](<../15_Machine_learning/online_feature_store/_index.md>).

## Additional resources

- [Databricks Online Feature Stores](<../15_Machine_learning/online_feature_store/_index.md>)
- [Serve feature tables](<../15_Machine_learning/feature_function_serving/_index.md>)
- [Use features in online workflows](<../15_Machine_learning/online_workflows.md>)
- [Autoscaling](<autoscaling.md>)
