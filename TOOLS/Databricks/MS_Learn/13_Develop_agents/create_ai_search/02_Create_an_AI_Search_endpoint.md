---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/create_ai_search/02_Create_an_AI_Search_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create AI Search endpoints and indexes - Create an AI Search endpoint

[← Requirements](<01_Requirements.md>) · [(Optional) Create and configure an endpoint to serve the embedding model →](<03_Optional_Create_and_configure_an_e.md>) · section 2/5 of [Create AI Search endpoints and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Create Databricks AI Search endpoints and indexes using the UI, Python SDK, or REST API, and configure an endpoint to serve the embedding model of your choice.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/create-ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create an AI Search endpoint using the Databricks UI, Python SDK, or the API.

### Create an AI Search endpoint using the UI

Follow these steps to create an AI Search endpoint using the UI.

1. In the left sidebar, click **Compute**.
2. Click the **AI Search** tab and click **Create endpoint**.

   ![Create AI Search compute.](<../../_media/create_endpoint_d1ba03_3d6513.png>)
3. The **Create endpoint form** opens. Enter a name for this endpoint.

   ![Create AI Search endpoint dialog.](<../../_media/vector_search_create_endpoint_514925_125102.png>)
4. In the **Type** field, select **Standard** or **Storage Optimized**. See  [Endpoint options](<../ai_search/03_Endpoint_options.md#endpoint-options>).
5. (Optional) Under **Advanced settings**, select a usage policy. See [AI Search usage policies](<../budget_policies.md>).
6. Click **Confirm**.

### Create an AI Search endpoint using the Python SDK

The following example uses the [create\_endpoint()](https://api-docs.databricks.com/python/ai-search/databricks.ai_search.html#databricks.ai_search.client.AISearchClient.create_endpoint) SDK function to create an AI Search endpoint.

```python
# The following line automatically generates a PAT Token for authentication
client = AISearchClient()

# The following line uses the service principal token for authentication
# client = AISearchClient(service_principal_client_id=<CLIENT_ID>,service_principal_client_secret=<CLIENT_SECRET>)

client.create_endpoint(
    name="vector_search_endpoint_name",
    endpoint_type="STANDARD" # or "STORAGE_OPTIMIZED"
)
```

### Create an AI Search endpoint using the REST API

See the REST API reference documentation: [POST /api/2.0/vector-search/endpoints](https://docs.databricks.com/api/workspace/vectorsearchendpoints/createendpoint).

### Create a vector search endpoint using Declarative Automation Bundles

You can define a vector search endpoint as a resource in Declarative Automation Bundles to manage it as code alongside your jobs, pipelines, and other workspace assets. For an overview of bundles, see [What are Declarative Automation Bundles?](<../../23_Developers/bundles_ac2b9f.md>).

Note

Defining vector search endpoints in a bundle is only supported with the [direct deployment engine](<../../23_Developers/direct.md>) and requires Databricks CLI version 1.1.0 or later.

The following example defines a standard vector search endpoint:

```yaml
resources:
  vector_search_endpoints:
    my_vector_search_endpoint:
      name: my_vector_search_endpoint
      endpoint_type: STANDARD
```

For the full list of supported fields, including `endpoint_type`, `budget_policy_id`, `min_qps`, and `permissions`, see [vector\_search\_endpoint](<../../23_Developers/resources/_index.md>).

### Create an endpoint with a target QPS for high-throughput workloads

For high-throughput workloads, you can create an endpoint with a target QPS. This feature is available for standard endpoints only.

To set a target QPS, use the `target_qps` parameter. See  [Scale endpoint throughput with high QPS](<../best_practices/_index.md>).

Important

Setting `target_qps` provisions additional capacity, which increases the cost of the endpoint. You are charged for this additional capacity regardless of actual query traffic. Throughput scaling is best-effort and not guaranteed.

```python
client.create_endpoint(
    name="vector_search_endpoint_name",
    endpoint_type="STANDARD",
    target_qps=500,  # target QPS for high-throughput workloads
)
```

To change the target QPS on an existing endpoint, use `update_endpoint()`.

```python
from databricks.ai_search.client import AISearchClient

client = AISearchClient()

# Set or update target QPS
response = client.update_endpoint(name="vector_search_endpoint_name", target_qps=500)

# Check scaling status
scaling_info = response.get("endpoint", {}).get("scaling_info", {})
print(f"State: {scaling_info.get('state')}")  # SCALING_CHANGE_IN_PROGRESS or SCALING_CHANGE_APPLIED
```

After updating target QPS, sync your indexes to apply the new configuration.
