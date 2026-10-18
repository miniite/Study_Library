---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/55_model_provider_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - model\_provider\_service

[← mcp\_service](<54_mcp_service.md>) · [model\_service →](<56_model_service.md>) · section 55/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 55/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The model provider service resource allows you to define [model provider services](https://docs.databricks.com/api/ai-gateway/v1/model-provider-service) in a bundle. A model provider service configures authentication and routing to an external model provider, such as OpenAI, Azure OpenAI, Anthropic, or Amazon Bedrock, through AI Gateway.

Model provider services are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.model\_provider\_services](https://databricks.github.io/cli/python/databricks.bundles.model_provider_services.html).

Note

Using Declarative Automation Bundles to define model provider services is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 1.17.0*

```yaml
model_provider_services:
  <model_provider_service-name>:
    <model_provider_service-field-name>: <model_provider_service-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `comment` | String | A comment or description for the model provider service. *Added in Databricks CLI version 1.17.0* |
| `config` | Map | Behavioral configuration for the model provider service: provider authentication and provider-specific fields, the catalog of models this provider service can route to, and the passthrough policy that governs how request headers, query parameters, and unmanaged subpaths cross the trust boundary to the upstream provider. See [model\_provider\_service.config](#model_provider_service-config). *Added in Databricks CLI version 1.17.0* |
| `grants` | Sequence | The grants associated with the model provider service. See [grant](#grants). *Added in Databricks CLI version 1.17.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.17.0* |
| `model_provider_service_id` | String | Required. The ID to use for the model provider service. This becomes the final component of the service's resource name. *Added in Databricks CLI version 1.17.0* |
| `parent` | String | Required. The Unity Catalog schema in which to create the model provider service, in the format `schemas/{catalog}.{schema}`. *Added in Databricks CLI version 1.17.0* |

### model\_provider\_service.config

**`Type: Map`**

Behavioral configuration for the model provider service.

*Added in Databricks CLI version 1.17.0*

| Key | Type | Description |
| --- | --- | --- |
| `allow_all_targets` | Boolean | When true, accepts any model exposed by the upstream provider; `targets` is not required and does not restrict routability. When false, only models listed in `targets` are routable. Defaults to false. *Added in Databricks CLI version 1.17.0* |
| `amazon_bedrock` | Map | Amazon Bedrock provider configuration. *Added in Databricks CLI version 1.17.0* |
| `anthropic` | Map | Anthropic provider configuration. Exactly one of `direct` or `relayed` must be set on create; the two are mutually exclusive. *Added in Databricks CLI version 1.17.0* |
| `azure_openai` | Map | Azure OpenAI provider configuration. *Added in Databricks CLI version 1.17.0* |
| `custom` | Map | Custom OpenAI-compatible provider configuration with bearer-token authentication. *Added in Databricks CLI version 1.17.0* |
| `forward_headers` | Boolean | Whether to forward incoming HTTP headers to the upstream provider. Defaults to false and is configured for the entire provider service, not per request. Upstream authentication is configured separately in the provider-specific configuration. *Added in Databricks CLI version 1.17.0* |
| `forward_query_parameters` | Boolean | Whether to forward incoming query parameters to the upstream provider. Defaults to false and is configured for the entire provider service, not per request. *Added in Databricks CLI version 1.17.0* |
| `forward_unmanaged_paths` | Boolean | Whether to proxy paths that AI Gateway does not recognize as configured provider-native API types. Defaults to false. When true, these paths are forwarded unchanged to the upstream provider. When false, only recognized API paths are served. Enabling this broadens the upstream API surface exposed through the provider service. *Added in Databricks CLI version 1.17.0* |
| `gemini_enterprise` | Map | Gemini Enterprise provider configuration. *Added in Databricks CLI version 1.17.0* |
| `inference_table` | Map | Payload logging configuration for requests sent directly to this provider service. Requests routed through a model service are captured by that model service's inference table instead. *Added in Databricks CLI version 1.17.0* |
| `microsoft_foundry` | Map | Microsoft Foundry provider configuration. *Added in Databricks CLI version 1.17.0* |
| `openai` | Map | OpenAI provider configuration. *Added in Databricks CLI version 1.17.0* |
| `provider_type` | String | External model provider. Required on create and immutable thereafter. Set the matching provider-specific configuration, such as `openai`, `azure_openai`, or `amazon_bedrock`. Valid values are `EXTERNAL_MODEL_PROVIDER_TYPE_OPENAI`, `EXTERNAL_MODEL_PROVIDER_TYPE_AZURE_OPENAI`, `EXTERNAL_MODEL_PROVIDER_TYPE_ANTHROPIC`, `EXTERNAL_MODEL_PROVIDER_TYPE_AMAZON_BEDROCK`, `EXTERNAL_MODEL_PROVIDER_TYPE_CUSTOM`, `EXTERNAL_MODEL_PROVIDER_TYPE_MICROSOFT_FOUNDRY`, and `EXTERNAL_MODEL_PROVIDER_TYPE_GEMINI_ENTERPRISE`. *Added in Databricks CLI version 1.17.0* |
| `rate_limits` | Sequence | Rate limits for requests sent directly to this provider service. Requests routed through a model service use that model service's rate limits instead. *Added in Databricks CLI version 1.17.0* |
| `targets` | Sequence | Models and provider-native API types exposed by this provider service. Each entry must include at least one `native_api_types` value. When `allow_all_targets` is false, at least one entry is required and model service destinations can reference only listed models. When `allow_all_targets` is true, any upstream model is routable; entries in this list provide API-type metadata without restricting other models. *Added in Databricks CLI version 1.17.0* |

#### Example

```yaml
resources:
  model_provider_services:
    my_model_provider_service:
      parent: schemas/main.myschema
      model_provider_service_id: myservice
      comment: comment1
      config:
        provider_type: EXTERNAL_MODEL_PROVIDER_TYPE_CUSTOM
        targets:
          - model: gpt-4o
            native_api_types:
              - openai/v1/chat/completions
        custom:
          direct:
            base_url: https://api.example.com/v1
            api_key:
              plaintext: my-api-key
```
