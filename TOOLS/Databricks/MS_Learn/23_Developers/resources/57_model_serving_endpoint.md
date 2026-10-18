---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/57_model_serving_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - model\_serving\_endpoint

[← model\_service](<56_model_service.md>) · [pipeline →](<58_pipeline.md>) · section 57/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 57/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The model\_serving\_endpoint resource allows you to define [model serving endpoints](https://docs.databricks.com/api/workspace/servingendpoints/create). See [Manage model serving endpoints](<../../15_Machine_learning/manage_serving_endpoints/_index.md>).

Model serving endpoints are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.model\_serving\_endpoints](https://databricks.github.io/cli/python/databricks.bundles.model_serving_endpoints.html).

```yaml
model_serving_endpoints:
  <model_serving_endpoint-name>:
    <model_serving_endpoint-field-name>: <model_serving_endpoint-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `ai_gateway` | Map | The AI Gateway configuration for the serving endpoint. NOTE: Only external model and provisioned throughput endpoints are currently supported. See [ai\_gateway](#model_serving_endpoint-ai_gateway). *Added in Databricks CLI version 0.230.0* |
| `budget_policy_id` | String | The ID of the budget policy to use for this endpoint. *Added in Databricks CLI version 0.244.0* |
| `config` | Map | The core config of the serving endpoint. See [config](#model_serving_endpoint-config). |
| `description` | String | A description for the serving endpoint. *Added in Databricks CLI version 0.260.0* |
| `email_notifications` | Map | Email notifications configuration for the serving endpoint. See [email\_notifications](#model_serving_endpoint-email_notifications). *Added in Databricks CLI version 0.264.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `name` | String | The name of the serving endpoint. This field is required and must be unique across a Databricks workspace. An endpoint name can consist of alphanumeric characters, dashes, and underscores. |
| `permissions` | Sequence | The model serving endpoint's permissions. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). |
| `rate_limits` | Sequence | Deprecated. Rate limits to be applied to the serving endpoint. Use AI Gateway to manage rate limits. |
| `route_optimized` | Boolean | Enable route optimization for the serving endpoint. |
| `tags` | Sequence | Tags to be attached to the serving endpoint and automatically propagated to billing logs. |
| `telemetry_config` | Map | The configuration for persisting endpoint telemetry (logs, traces, and metrics) to Unity Catalog tables. See [telemetry\_config](#model_serving_endpoint-telemetry_config). *Added in Databricks CLI version 1.6.0* |

### model\_serving\_endpoint.telemetry\_config

**`Type: Map`**

The configuration for persisting endpoint telemetry (logs, traces, and metrics) to Unity Catalog tables.

*Added in Databricks CLI version 1.6.0*

| Key | Type | Description |
| --- | --- | --- |
| `enabled_telemetry_features` | Sequence | The telemetry signals to enable for this endpoint. If empty or omitted, all signals are enabled; otherwise only the listed signals are enabled. *Added in Databricks CLI version 1.14.0* |
| `inference_table_config` | Map | The configuration for inference table payload logging, including sampling. *Added in Databricks CLI version 1.6.0* |
| `table_names` | Map | The Unity Catalog tables to which endpoint telemetry (logs, traces, and metrics) is exported. Provide this to create a new telemetry profile for the endpoint from the given tables. *Added in Databricks CLI version 1.10.0* |
| `telemetry_profile_id` | String | The ID of an existing telemetry profile to apply to this endpoint. Provide this to reuse a telemetry profile that has already been created, instead of specifying `table_names`. *Added in Databricks CLI version 1.10.0* |

### model\_serving\_endpoint.email\_notifications

**`Type: Map`**

Email notifications configuration for the serving endpoint.

| Key | Type | Description |
| --- | --- | --- |
| `on_update_failure` | Sequence | A list of email addresses to be notified when an endpoint fails to update its configuration or state. |
| `on_update_success` | Sequence | A list of email addresses to be notified when an endpoint successfully updates its configuration or state. |

### model\_serving\_endpoint.ai\_gateway

**`Type: Map`**

AI Gateway configuration for the serving endpoint.

| Key | Type | Description |
| --- | --- | --- |
| `fallback_config` | Map | Configuration for traffic fallback which auto fallbacks to other served entities if the request to a served entity fails with certain error codes, to increase availability. See [fallback\_config](#model_serving_endpoint-ai_gateway-fallback_config). |
| `guardrails` | Map | Guardrail configuration. See [guardrails](#model_serving_endpoint-ai_gateway-guardrails). |
| `inference_table_config` | Map | Configuration for inference logging to Unity Catalog tables. See [inference\_table\_config](#model_serving_endpoint-ai_gateway-inference_table_config). |
| `rate_limits` | Sequence | Rate limit configurations. |
| `usage_tracking_config` | Map | Configuration for tracking usage. See [usage\_tracking\_config](#model_serving_endpoint-ai_gateway-usage_tracking_config). |

#### model\_serving\_endpoint.ai\_gateway.fallback\_config

**`Type: Map`**

Configuration for traffic fallback which auto fallbacks to other served entities if a request fails with certain error codes.

| Key | Type | Description |
| --- | --- | --- |
| `enabled` | Boolean | Whether fallback is enabled for this endpoint. |

#### model\_serving\_endpoint.ai\_gateway.guardrails

**`Type: Map`**

The AI gateway guardrails configuration.

| Key | Type | Description |
| --- | --- | --- |
| `input` | Map | Input guardrails configuration with fields like `safety`, `pii`. |
| `output` | Map | Output guardrails configuration with fields like `safety`, `pii`. |
| `invalid_keywords` | Sequence | A list of keywords to block. |

#### model\_serving\_endpoint.ai\_gateway.inference\_table\_config

**`Type: Map`**

Configuration for inference logging to Unity Catalog tables.

| Key | Type | Description |
| --- | --- | --- |
| `catalog_name` | String | The name of the catalog in Unity Catalog. |
| `schema_name` | String | The name of the schema in Unity Catalog. |
| `table_name_prefix` | String | The prefix for inference table names. |
| `enabled` | Boolean | Whether inference table logging is enabled. |

#### model\_serving\_endpoint.ai\_gateway.usage\_tracking\_config

**`Type: Map`**

The AI gateway configuration for tracking usage.

| Key | Type | Description |
| --- | --- | --- |
| `enabled` | Boolean | Whether usage tracking is enabled. |

### model\_serving\_endpoint.config

**`Type: Map`**

The core configuration of the serving endpoint.

| Key | Type | Description |
| --- | --- | --- |
| `served_entities` | Sequence | A list of served entities for the endpoint to serve. Each served entity contains fields like `entity_name`, `entity_version`, `workload_size`, `scale_to_zero_enabled`, `workload_type`, `environment_vars`. |
| `served_models` | Sequence | (Deprecated: use `served_entities` instead) A list of served models for the endpoint to serve. |
| `traffic_config` | Map | The traffic config defining how invocations to the serving endpoint should be routed. See [traffic\_config](#model_serving_endpoint-config-traffic_config). |

#### model\_serving\_endpoint.config.traffic\_config

**`Type: Map`**

The traffic config defining how invocations to the serving endpoint should be routed.

| Key | Type | Description |
| --- | --- | --- |
| `routes` | Sequence | A list of routes for traffic distribution. Each route contains `served_model_name` and `traffic_percentage`. |

#### Example

The following example defines a Unity Catalog model serving endpoint:

```yaml
resources:
  model_serving_endpoints:
    uc_model_serving_endpoint:
      name: 'uc-model-endpoint'
      config:
        served_entities:
          - entity_name: 'myCatalog.mySchema.my-ads-model'
            entity_version: '10'
            workload_size: 'Small'
            scale_to_zero_enabled: 'true'
        traffic_config:
          routes:
            - served_model_name: 'my-ads-model-10'
              traffic_percentage: '100'
      tags:
        - key: 'team'
          value: 'data science'
```
