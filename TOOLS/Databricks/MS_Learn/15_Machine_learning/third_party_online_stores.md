---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/third_party_online_stores"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/third-party-online-stores"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Third-party online stores

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/third-party-online-stores)

<!-- explainer:start -->
> **From Microsoft Learn** - Use third-party online stores such as Amazon DynamoDB and Azure Cosmos DB with Databricks Feature Store for real-time serving of feature values.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/third-party-online-stores](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/third-party-online-stores); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For real-time serving of feature values, Databricks recommends using [Databricks Online Feature Stores](<online_feature_store/_index.md>).

With third-party online stores, you publish feature tables to a low-latency database and deploy the model or feature spec to a REST endpoint for real-time serving of feature values.

Databricks Feature Store also supports automatic feature lookup. In this case, the input values provided by the client include values that are only available at the time of inference. The model incorporates logic to automatically fetch the feature values it needs from the provided input values.

The diagram illustrates the relationship between MLflow and Feature Store components for real-time serving.

![Feature Store workflow with online lookup](<../_media/fs_flow_online_lookup_985566_df3344.png>)

Databricks Feature Store supports these online stores:

| Online store provider | Publish with Feature Engineering in Unity Catalog | Publish with legacy Workspace Feature Store | Feature lookup in Model Serving |
| --- | --- | --- | --- |
| Azure Cosmos DB [1] | X | X (Feature Store client v0.5.0 and above) | X |
| Azure MySQL (Single Server) |  | X |  |
| Azure SQL Server |  | X |  |

[1] For important information about Cosmos DB requirements, see [Cosmos DB compatibility notes](<publish_features.md#cosmosdb-compatibility>).

## Start using online stores

See the following articles to get started with online stores:

- [Authentication for working with third-party online stores](<fs_authentication.md>)
- [Publish features to a third-party online store](<publish_features.md>)
- [Model Serving with automatic feature lookup](<automatic_feature_lookup.md>) (includes example notebook)
