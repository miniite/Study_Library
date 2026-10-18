---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/configure_ai_gateway_endpoints/03_Usage_tracking_table_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-ai-gateway-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure governance on model serving endpoints (legacy) - Usage tracking table schemas

[← Configure AI Gateway (legacy) using the UI](<02_Configure_AI_Gateway_legacy_using.md>) · [overview ↑](<_index.md>) · section 3/3 of [Configure governance on model serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Configure usage tracking, payload logging, rate limits, and guardrails on a model serving endpoint (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-ai-gateway-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-ai-gateway-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections summarize the usage tracking table schemas for the `system.serving.served_entities` and `system.serving.endpoint_usage` system tables.

### `system.serving.served_entities` usage tracking table schema

The `system.serving.served_entities` usage tracking system table has the following schema:

| Column name | Description | Type |
| --- | --- | --- |
| `served_entity_id` | The unique ID of the served entity. | STRING |
| `account_id` | The customer account ID for OpenSharing. | STRING |
| `workspace_id` | The customer workspace ID of the serving endpoint. | STRING |
| `created_by` | The name of the creator. Can be a user, service principal, or group name. For pay-per-token endpoints, this is `System-User` | STRING |
| `endpoint_name` | The name of the serving endpoint. | STRING |
| `endpoint_id` | The unique ID of the serving endpoint. | STRING |
| `served_entity_name` | The name of the served entity. | STRING |
| `entity_type` | Type of the entity that is served. Can be `FEATURE_SPEC`, `EXTERNAL_MODEL`, `FOUNDATION_MODEL`, or `CUSTOM_MODEL` | STRING |
| `entity_name` | The underlying name of the entity. Different from the `served_entity_name` which is a user provided name. For example, `entity_name` is the name of the Unity Catalog model. | STRING |
| `entity_version` | The version of the served entity. | STRING |
| `endpoint_config_version` | The version of the endpoint configuration. | INT |
| `task` | The task type. Can be `llm/v1/chat`, `llm/v1/completions`, or `llm/v1/embeddings`. | STRING |
| `external_model_config` | Configurations for external models. For example, `{Provider: OpenAI}` | STRUCT |
| `foundation_model_config` | Configurations for foundation models. For example,`{min_provisioned_throughput: 2200, max_provisioned_throughput: 4400}` | STRUCT |
| `custom_model_config` | Configurations for custom models. For example,`{ min_concurrency: 0, max_concurrency: 4, compute_type: CPU }` | STRUCT |
| `feature_spec_config` | Configurations for feature specifications. For example, `{ min_concurrency: 0, max_concurrency: 4, compute_type: CPU }` | STRUCT |
| `change_time` | Timestamp of change for the served entity. | TIMESTAMP |
| `endpoint_delete_time` | Timestamp of entity deletion. The endpoint is the container for the served entity. After the endpoint is deleted, the served entity is also deleted. | TIMESTAMP |

### `system.serving.endpoint_usage` usage tracking table schema

The `system.serving.endpoint_usage` usage tracking system table has the following schema:

| Column name | Description | Type |
| --- | --- | --- |
| `account_id` | The customer account ID. | STRING |
| `workspace_id` | The customer workspace id of the serving endpoint. | STRING |
| `client_request_id` | The user provided request identifier that can be specified in the model serving request body. For custom model endpoints, this is not supported for requests larger than 4MiB. | STRING |
| `databricks_request_id` | A Azure Databricks generated request identifier attached to all model serving requests. | STRING |
| `requester` | The ID of the user or service principal whose permissions are used for the invocation request of the serving endpoint. | STRING |
| `status_code` | The HTTP status code that was returned from the model. | INTEGER |
| `request_time` | The timestamp at which the request is received. | TIMESTAMP |
| `input_token_count` | The token count of the input. This will be 0 for custom model requests. | LONG |
| `output_token_count` | The token count of the output. This will be 0 for custom model requests. | LONG |
| `input_character_count` | The character count of the input string or prompt. This will be 0 for custom model requests. | LONG |
| `output_character_count` | The character count of the output string of the response. This will be 0 for custom model requests. | LONG |
| `usage_context` | The user provided map containing identifiers of the end user or the customer application that makes the call to the endpoint. See [Further define usage with `usage_context`](#usage-context). For custom model endpoints, this is not supported for requests larger than 4MiB. | MAP |
| `request_streaming` | Whether the request is in stream mode. | BOOLEAN |
| `served_entity_id` | The unique ID used to join with the `system.serving.served_entities` dimension table to lookup information about the endpoint and served entity. | STRING |

### Further define usage with `usage_context`

When you query an external model with usage tracking enabled, you can provide the `usage_context` parameter with type `Map[String, String]`. The usage context mapping appears in the usage tracking table in the `usage_context` column. The `usage_context` map size cannot exceed 10 KiB.

```bash
{
  "messages": [
    {
      "role": "user",
      "content": "What is Databricks?"
    }
  ],
  "max_tokens": 128,
  "usage_context":
    {
      "use_case": "external",
      "project": "project1",
      "priority": "high",
      "end_user_to_charge": "abcde12345",
      "a_b_test_group": "group_a"
    }
}
```

If you're using the OpenAI Python client, you can specify the `usage_context` by including it in the `extra_body` parameter.

```python
from openai import OpenAI

client = OpenAI(
    api_key="dapi-your-databricks-token",
    base_url="https://example.staging.cloud.databricks.com/serving-endpoints"
)

response = client.chat.completions.create(
    model="databricks-claude-sonnet-4-5",
    messages=[{"role": "user", "content": "What is Databricks?"}],
    temperature=0,
    extra_body={"usage_context": {"project": "project1"}},
)
answer = response.choices[0].message.content
print("Answer:", answer)
```

Account admins can aggregate different rows based on the usage context to get insights and can join this information with the information in the payload logging table. For example, you can add `end_user_to_charge` to the `usage_context` for tracking cost attribution for end users.

## Monitor endpoint usage

To monitor endpoint usage, you can join the system tables and inference tables for your endpoint.

### Join system tables

This example applies to external, provisioned throughput, pay-per-token, and custom model endpoints.

To join the `endpoint_usage` and `served_entities` system tables, use the following SQL:

```sql
SELECT * FROM system.serving.endpoint_usage as eu
JOIN system.serving.served_entities as se
ON eu.served_entity_id = se.served_entity_id
WHERE created_by = "\<user_email\>";
```

## Update AI Gateway (legacy) features on endpoints

You can update AI Gateway (legacy) features on model serving endpoints that had them previously enabled and endpoints that did not. Updates to AI Gateway (legacy) configurations take about 20-40 seconds to be applied, however rate limiting updates can take up to 60 seconds.

The following shows how to update AI Gateway (legacy) features on a model serving endpoint using the Serving UI.

In the **Gateway** section of the endpoint page, you can see which features are enabled. To update these features, click **Edit AI Gateway**.

![Update AI Gateway (legacy) features](<../../_media/update_ai_gateway_649086_4851b7.png>)

## Notebook example

The following notebook shows how to programmatically enable and use Databricks AI Gateway (legacy) features to manage and govern models from providers. See the [PUT /api/2.0/serving-endpoints/{name}/ai-gateway](https://docs.databricks.com/api/workspace/servingendpoints/putaigateway) for REST API details.

#### Enable Databricks AI Gateway (legacy) features notebook

[Get notebook](https://docs.databricks.com/notebooks/source/ai-gateway/enable-gateway-features.html)

## Additional resources

- [Governance for model serving endpoints (legacy)](<../overview_serving_endpoints.md>).
- [Log requests and responses for serving endpoints (legacy)](<../inference_tables_serving_endpoints/_index.md>).
