---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_foundation_model_endpoints/03_Update_model_serving_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create foundation model serving endpoints - Update model serving endpoints

[← Create an external model serving endpoint](<02_Create_an_external_model_serving_e.md>) · [overview ↑](<_index.md>) · section 3/3 of [Create foundation model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to format scoring requests for your served foundation model, and how to send those requests to the model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After enabling a model endpoint, you can set the compute configuration as desired. This configuration is particularly helpful if you need additional resources for your model. Workload size and compute configuration play a key role in what resources are allocated for serving your model.

Until the new configuration is ready, the old configuration keeps serving prediction traffic. While there is an update in progress, another update cannot be made. In the Serving UI, you can cancel an in progress configuration update by selecting **Cancel update** on the top right of the endpoint's details page. This functionality is only available in the Serving UI.

When an `external_model` is present in an endpoint configuration, the served entities list can only have one served\_entity object. Existing endpoints with an `external_model` can not be updated to no longer have an `external_model`. If the endpoint is created without an `external_model`, you cannot update it to add an `external_model`.

### REST API

To update your endpoint see the REST API [update configuration documentation](https://docs.databricks.com/api/workspace/servingendpoints/updateconfig) for request and response schema details.

```json
{
  "name": "openai_endpoint",
  "served_entities": [
    {
      "name": "openai_chat",
      "external_model": {
        "name": "gpt-4",
        "provider": "openai",
        "task": "llm/v1/chat",
        "openai_config": {
          "openai_api_key": "{{secrets/my_scope/my_openai_api_key}}"
        }
      }
    }
  ]
}
```

### MLflow Deployments SDK

To update your endpoint see the REST API [update configuration documentation](https://docs.databricks.com/api/workspace/servingendpoints/updateconfig) for request and response schema details.

```python
from mlflow.deployments import get_deploy_client

client = get_deploy_client("databricks")
endpoint = client.update_endpoint_config(
    endpoint="chat",
    config={
        "served_entities": [
            {
                "name": "chats",
                "external_model": {
                    "name": "gpt-4",
                    "provider": "openai",
                    "task": "llm/v1/chat",
                    "openai_config": {
                        "openai_api_key": "{{secrets/scope/key}}",
                    },
                },
            }
        ],
    },
)
assert endpoint == {
    "name": "chats",
    "creator": "alice@company.com",
    "creation_timestamp": 0,
    "last_updated_timestamp": 0,
    "state": {...},
    "config": {...},
    "tags": [...],
    "id": "88fd3f75a0d24b0380ddc40484d7a31b",
  }

rate_limits = client.update_endpoint_rate_limits(
    endpoint="chat",
    config={
        "rate_limits": [
            {
                "key": "user",
                "renewal_period": "minute",
                "calls": 10,
            }
        ],
    },
)
assert rate_limits == {
    "rate_limits": [
        {
            "key": "user",
            "renewal_period": "minute",
            "calls": 10,
        }
    ],
}
```

## Additional resources

- [AI Gateway-enabled inference tables](<../inference_tables_serving_endpoints/_index.md>)
- [Use foundation models](<../score_foundation_models/_index.md>).
- [External models](<../external_models/_index.md>).
