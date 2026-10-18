---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/online_workflows"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use features in online workflows

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-workflows)

<!-- explainer:start -->
> **From Microsoft Learn** - Serve features in real time on Databricks with automatic feature lookup from online stores and on-demand feature computation during model inference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-workflows](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/online-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Feature Serving makes data in the Databricks platform available to models or applications deployed outside of Azure Databricks. You can sync data to an [Online Feature Store](<online_feature_store/_index.md>) using either [Feature Views](<feature_views/_index.md>) or [feature tables](<feature_tables_uc/_index.md>), then bundle features into a [FeatureSpec](<concepts_4edb7e.md#featurespec>) that you can serve through a [feature serving endpoint](<feature_function_serving/_index.md>).

The same infrastructure powers both feature serving and model serving endpoints, so they share capabilities such as autoscaling, high availability, [observability](<monitor_diagnose_endpoints.md>), and [route optimization](<route_optimization.md>).

Databricks provides three options for serving features:

1. [Model serving endpoints](<model_serving/_index.md>) come with [automatic feature lookup](<automatic_feature_lookup.md>) built in for models logged via the Feature Engineering client. When you train and log the model, Databricks captures the feature lineage and performs the lookup automatically as part of the model serving request.
2. [Feature serving endpoints](<feature_function_serving/_index.md>) are best when you consume features outside of Databricks, such as in an externally hosted model or a rules engine. The endpoint returns features directly and can combine feature lookups with [on-demand feature computation](#on-demand-features) in a single request.
3. [Direct Lakebase queries](<../08_Lakebase_Postgres/connect.md>) may be the right choice for latency-sensitive feature lookups where every millisecond matters and you consume features outside Databricks model serving. Create your online store and set up the correct sync ([materialization](<materialized_features/_index.md>) for Feature Views, [publishing](<online_feature_store/04_Publish_a_feature_table_to_an_onli.md#publish-a-feature-table>) for feature tables), then query Lakebase like any other database. This pattern does not support Sawtooth Feature Views, On Demand Features, or feature names beyond 64 characters.

## Automatic feature lookup

When you train a model using Databricks Feature Store and serve it with Databricks Model Serving, the model automatically looks up feature values from a [Databricks Online Feature Store](<online_feature_store/_index.md>) or a [third-party online store](<third_party_online_stores.md>). This happens automatically with no setup required.

When a scoring request comes in to the model, Model Serving automatically retrieves the published feature values needed by the model. In this way, the most recent feature values are always used for predictions. For details and example notebooks, see [Model Serving with automatic feature lookup](<automatic_feature_lookup.md>).

The following diagram illustrates the relationship between the platform components for real-time serving.

![Feature Store workflow with online lookup](<../_media/feature_lookup_platform_components_1cfd1_a4794e.png>)

## Feature serving endpoints

For customers who run models outside of Databricks, serving feature data provides a single interface that serves pre-materialized feature data from your Lakehouse alongside on-demand features. It also includes the following benefits:

- Simplicity. Databricks handles the infrastructure. With a single API call, Databricks creates a production-ready serving environment.
- High availability and scalability. Feature Serving endpoints automatically scale up and down to adjust to the volume of serving requests.
- Security. Endpoints are deployed in a secure network boundary and use dedicated compute that terminates when the endpoint is deleted or scaled to zero.

## On-demand features

Machine learning models for real-time applications often require the most recent feature values. In the example shown in the diagram, one feature for a restaurant recommendation model is the user's current distance from a restaurant. This feature must be calculated “on demand”, that is, at the time of the scoring request. Upon receiving a scoring request, the model looks up the restaurant's location, and then applies a pre-defined function to calculate the distance between the user's current location and the restaurant. That distance is passed as an input to the model, along with other precomputed features from the feature store.

For more information, see [Compute features on-demand](<on_demand_features/_index.md>).

![compute features on demand workflow](<../_media/on_demand_feature_03d43c_91fb23.png>)
