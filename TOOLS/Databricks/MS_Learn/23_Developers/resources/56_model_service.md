---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/56_model_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - model\_service

[← model\_provider\_service](<55_model_provider_service.md>) · [model\_serving\_endpoint →](<57_model_serving_endpoint.md>) · section 56/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 56/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The model service resource allows you to define [model services](https://docs.databricks.com/api/ai-gateway/v1/model-service) in a bundle. A model service is a governed AI Gateway endpoint that routes requests to one or more destinations, such as a model provider service or a Databricks foundation model.

Model services are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.model\_services](https://databricks.github.io/cli/python/databricks.bundles.model_services.html).

Note

Using Declarative Automation Bundles to define model services is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 1.17.0*

```yaml
model_services:
  <model_service-name>:
    <model_service-field-name>: <model_service-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `comment` | String | A comment or description for the model service. *Added in Databricks CLI version 1.17.0* |
| `config` | Map | Operational configuration wrapped around the model service resource. See [model\_service.config](#model_service-config). *Added in Databricks CLI version 1.17.0* |
| `grants` | Sequence | The grants associated with the model service. See [grant](#grants). *Added in Databricks CLI version 1.17.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.17.0* |
| `model_service_id` | String | Required. The ID to use for the model service. This becomes the final component of the service's resource name. *Added in Databricks CLI version 1.17.0* |
| `parent` | String | Required. The Unity Catalog schema in which to create the model service, in the format `schemas/{catalog}.{schema}`. *Added in Databricks CLI version 1.17.0* |

### model\_service.config

**`Type: Map`**

Operational configuration wrapped around the model service resource.

*Added in Databricks CLI version 1.17.0*

| Key | Type | Description |
| --- | --- | --- |
| `inference_table` | Map | Inference table configuration for payload logging. *Added in Databricks CLI version 1.17.0* |
| `rate_limits` | Sequence | Rate limits applied to requests routed through this model service. *Added in Databricks CLI version 1.17.0* |
| `routing` | Map | Routing configuration: destinations and fallback. *Added in Databricks CLI version 1.17.0* |

#### Examples

```yaml
resources:
  model_services:
    my_model_service:
      parent: schemas/main.default
      model_service_id: test_ms_1
      comment: 'Routes chat traffic to a foundation model'
      config:
        routing:
          destinations:
            - name: primary
              destination_type: DESTINATION_TYPE_PAY_PER_TOKEN_FOUNDATION_MODEL
              pay_per_token_config:
                model: models/system.ai.databricks-gpt-5
              traffic_percentage: 100
```
