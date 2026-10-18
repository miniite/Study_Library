---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_function_serving/04_Create_an_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve feature tables - Create an endpoint

[← Add Python dependencies](<03_Add_Python_dependencies.md>) · [Query an endpoint →](<05_Query_an_endpoint.md>) · section 4/8 of [Serve feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Serve feature tables from Unity Catalog for real-time access using Feature Serving endpoints backed by a FeatureSpec, for models and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `FeatureSpec` defines the endpoint. For more information, see [Create custom model serving endpoints](<../create_manage_serving_endpoints/_index.md>), [the Python API documentation](https://api-docs.databricks.com/python/feature-engineering/latest/ml_features.endpoint_core_config.html), or the [Databricks SDK documentation](https://github.com/databricks/databricks-sdk-py/blob/e290be90ac0bcf8d01207f8186bc757890c75a09/databricks/sdk/service/serving.py#L159) for details.

Note

For workloads that are latency sensitive or require high queries per second, Model Serving offers route optimization on custom model serving endpoints, see [Route optimization on serving endpoints](<../route_optimization.md>).

### Databricks SDK - Python

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import EndpointCoreConfigInput, ServedEntityInput

workspace = WorkspaceClient()

# Create endpoint
workspace.serving_endpoints.create(
  name="my-serving-endpoint",
  config = EndpointCoreConfigInput(
    served_entities=[
    ServedEntityInput(
        entity_name="main.default.customer_features",
        scale_to_zero_enabled=True,
        workload_size="Small"
      )
    ]
  )
)
```

### Python API

```python
from databricks.feature_engineering.entities.feature_serving_endpoint import (
  ServedEntity,
  EndpointCoreConfig,
)

fe.create_feature_serving_endpoint(
  name="customer-features",
    config=EndpointCoreConfig(
    served_entities=ServedEntity(
      feature_spec_name="main.default.customer_features",
             workload_size="Small",
             scale_to_zero_enabled=True,
             instance_profile_arn=None,
    )
  )
)
```

### REST API

```bash
curl -X POST -u token:$DATABRICKS_API_TOKEN ${WORKSPACE_URL}/api/2.0/serving-endpoints \
    -H 'Content-Type: application/json' \
    -d '"name": "customer-features",
   "config": {
       "served_entities": [
           {
               "entity_name": "main.default.customer_features",
               "workload_size": "Small",
               "scale_to_zero_enabled": true
           }
       ]
   }'
```

To see the endpoint, click **Serving** in the left sidebar of the Databricks UI. When the state is **Ready**, the endpoint is ready to respond to queries. To learn more about Model Serving, see [Model Serving](<../model_serving/_index.md>).

### Save the augmented DataFrame in the inference table

For endpoints created starting February 2025, you can configure the model serving endpoint to log the augmented DataFrame that contains the looked-up feature values and function return values. The DataFrame is saved to the inference table for the served model.

For instructions on setting this configuration, see  [Log feature lookup DataFrames to inference tables](<../store_env_variable_model_serving/_index.md>).

For information about inference tables, see [Log requests and responses for serving endpoints (legacy)](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>).

## Get an endpoint

You can use the Databricks SDK or the Python API to get the metadata and status of an endpoint.

### Databricks SDK - Python

```python
from databricks.sdk import WorkspaceClient
workspace = WorkspaceClient()

endpoint = workspace.serving_endpoints.get(name="customer-features")
# print(endpoint)
```

### Python API

```python
endpoint = fe.get_feature_serving_endpoint(name="customer-features")
# print(endpoint)
```

## Get the schema of an endpoint

You can use the Databricks SDK or the REST API to get the schema of an endpoint. For more information about the endpoint schema, see [Get a model serving endpoint schema](<../manage_serving_endpoints/_index.md>).

### Databricks SDK - Python

```python
from databricks.sdk import WorkspaceClient
workspace = WorkspaceClient()

# Create endpoint
endpoint = workspace.serving_endpoints.get_open_api(name="customer-features")
```

### REST API

```bash
ACCESS_TOKEN=<token>
ENDPOINT_NAME=<endpoint name>

curl "https://example.databricks.com/api/2.0/serving-endpoints/$ENDPOINT_NAME/openapi" -H "Authorization: Bearer $ACCESS_TOKEN" -H "Content-Type: application/json"
```
