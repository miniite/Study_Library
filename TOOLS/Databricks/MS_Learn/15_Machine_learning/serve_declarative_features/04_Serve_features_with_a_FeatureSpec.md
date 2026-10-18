---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_declarative_features/04_Serve_features_with_a_FeatureSpec"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve Feature Views - Serve features with a `FeatureSpec`

[← Query the endpoint with RequestSource features](<03_Query_the_endpoint_with_RequestSou.md>) · [overview ↑](<_index.md>) · section 4/4 of [Serve Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Serve Feature Views online using model serving endpoints and Feature Serving endpoints backed by a FeatureSpec.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To serve Feature Views without a model, create a `FeatureSpec` that references the features and deploy it to a Feature Serving endpoint. The endpoint returns only the feature outputs requested in the spec. It computes intermediate values automatically without returning them unless you also request those features.

Register all of the features in Unity Catalog and create supported online materializations for the table- and stream-backed leaves before you create the endpoint.

Note

A `FeatureSpec` that contains Feature Views cannot also contain `FeatureLookup` or `FeatureFunction` definitions. Feature Views cannot be mixed with those definitions in the same `FeatureSpec`.

```python
from databricks.feature_engineering import FeatureEngineeringClient
from databricks.feature_engineering.entities.feature_serving_endpoint import (
    EndpointCoreConfig,
    ServedEntity,
)

fe = FeatureEngineeringClient()

# 1. Retrieve a registered Feature View
agg_feature = fe.get_feature(full_name="main.ecommerce.amount_sum_sliding_7d_1d")

# 2. Create a FeatureSpec that includes the Feature View
feature_spec_name = "main.ecommerce.transaction_feature_spec"
fe.create_feature_spec(name=feature_spec_name, features=[agg_feature])

# 3. Deploy a Feature Serving endpoint backed by the FeatureSpec
fe.create_feature_serving_endpoint(
    name="transaction-features",
    config=EndpointCoreConfig(
        served_entities=ServedEntity(
            feature_spec_name=feature_spec_name,
            workload_size="Small",
            scale_to_zero_enabled=True,
        )
    ),
)
```

Query the endpoint with the entity keys used to look up the materialized features:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

response = w.serving_endpoints.query(
    name="transaction-features",
    dataframe_records=[{"user_id": "user_123"}],
)
```

For more about Feature Serving endpoints see [Serve feature tables](<../feature_function_serving/_index.md>).

### Serve CustomUDF features and their dependencies

This example serves the transaction and margin features defined in the [`CustomUDF`](<../feature_views_api_reference/06_Feature_View_API_Supported_functio.md#customudf>) and [`FeatureViewSource`](<../feature_views_api_reference/_index.md>) examples. Use `databricks-feature-engineering` version 0.18.0 or above for these Feature Views APIs.

- `log_transaction_amount` applies `main.ecommerce.log_amount_udf` to the request's `transaction_amount` value using NumPy.
- `margin` uses `FeatureViewSource` to compute a margin from `revenue_sum_7d` and `cost_sum_7d`. These upstream features use `customer_id` as their entity key and `event_time` as their timeseries column.

Register both output features and every upstream feature before creating the spec. For this example, online-materialize only the `revenue_sum_7d` and `cost_sum_7d` leaves. Serving looks up their values and computes `margin` for each request.

Retrieve the registered `Feature` objects and pass them to `create_feature_spec`. Declare NumPy for online execution even if it is already listed in the UDF's `ENVIRONMENT` clause:

```python
from databricks.feature_engineering import FeatureEngineeringClient

fe = FeatureEngineeringClient()
log_transaction_amount = fe.get_feature(
    full_name="main.ecommerce.log_transaction_amount"
)
margin = fe.get_feature(full_name="main.ecommerce.margin")

fe.create_feature_spec(
    name="main.ecommerce.derived_transaction_features",
    features=[log_transaction_amount, margin],
    extra_pip_requirements=["numpy==1.26.4"],
)
```

Follow the endpoint creation steps above with `feature_spec_name="main.ecommerce.derived_transaction_features"` and an endpoint name such as `derived-transaction-features`. After the endpoint is ready, supply the lookup key and request-time value:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
response = w.serving_endpoints.query(
    name="derived-transaction-features",
    dataframe_records=[
        {"customer_id": "customer_123", "transaction_amount": 99.0},
    ],
)
```

The response contains only the requested `log_transaction_amount` and `margin` outputs, not the intermediate revenue and cost values. For dependency formats, wheel permissions, and installation troubleshooting, see [Add Python dependencies](<../feature_function_serving/_index.md>).
