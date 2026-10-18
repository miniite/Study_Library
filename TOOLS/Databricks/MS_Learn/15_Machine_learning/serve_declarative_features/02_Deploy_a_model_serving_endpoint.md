---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_declarative_features/02_Deploy_a_model_serving_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve Feature Views - Deploy a model serving endpoint

[← Permissions](<01_Permissions.md>) · [Query the endpoint with RequestSource features →](<03_Query_the_endpoint_with_RequestSou.md>) · section 2/4 of [Serve Feature Views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Serve Feature Views online using model serving endpoints and Feature Serving endpoints backed by a FeatureSpec.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/serve-declarative-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use an existing model serving endpoint, or use the Databricks SDK to create a new one. The model must be registered in Unity Catalog.

If a `CustomUDF` uses a user-defined function (UDF) that imports Python packages, pass them explicitly through `extra_pip_requirements` when you call `log_model`. See [Custom UDF dependencies](<../train_with_declarative_features/05_Custom_UDF_dependencies.md#custom-udf-dependencies>).

The following code shows how to create a new model serving endpoint. For more information, see [Create custom model serving endpoints](<../create_manage_serving_endpoints/_index.md>).

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import EndpointCoreConfigInput, ServedEntityInput

w = WorkspaceClient()

endpoint_name = "fraud-detection-endpoint"
model_name = "main.ecommerce.fraud_model"

w.serving_endpoints.create(
    name=endpoint_name,
    config=EndpointCoreConfigInput(
        name=endpoint_name,
        served_entities=[
            ServedEntityInput(
                entity_name=model_name,
                entity_version=1,
                max_provisioned_concurrency=4,
                min_provisioned_concurrency=0,
            )
        ],
    ),
)
```

## Query the endpoint

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

response = w.serving_endpoints.query(
    name="fraud-detection-endpoint",
    dataframe_records=[
        {"user_id": "user_123", "transaction_time": "2026-03-01T12:00:00"},
    ],
)
```
