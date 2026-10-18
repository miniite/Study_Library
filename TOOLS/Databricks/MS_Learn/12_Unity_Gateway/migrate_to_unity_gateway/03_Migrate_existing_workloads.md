---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/migrate_to_unity_gateway/03_Migrate_existing_workloads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to Unity Gateway - Migrate existing workloads

[← Start fresh with Unity Gateway](<02_Start_fresh_with_Unity_Gateway.md>) · [overview ↑](<_index.md>) · section 3/3 of [Migrate to Unity Gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Migrate legacy AI Gateway and model serving workloads to Unity Gateway, and route all AI traffic through Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you have active legacy AI Gateway workloads, follow these steps before you enable enforcement.

### Step 1: Identify active legacy usage

Find which legacy endpoints still receive traffic, in which workspaces, and who calls them.

1. Enable [usage tracking on your legacy endpoints](<../configure_ai_gateway_endpoints/_index.md>). Enabling it is idempotent, so it's safe to re-run.
2. Query the `system.serving.endpoint_usage` and `system.serving.served_entities` system tables for recent requests, callers, and last-request times. Only account admins can query these tables.

### Step 2: Configure model services and providers

Governance configured on a legacy endpoint doesn't carry over. The existing configuration stays on the legacy endpoint. Create or identify the model service or external model provider you need, then re-create the settings you rely on, such as [permissions](<../govern_model_services.md>), [rate limits](<../rate_limits.md>), [budgets](<../budgets.md>), [service policies](<../../27_Unity_Catalog/service_policies/_index.md>), [usage tracking](<../usage_tracking/_index.md>), [inference tables](<../inference_tables.md>), and [traffic routing and fallbacks](<../configure_traffic_splitting.md>). Also update any CI/CD or infrastructure-as-code workflows to use Unity Gateway APIs.

Migrate each workload type to the following target:

| Existing workload | Migration target |
| --- | --- |
| Azure Databricks-hosted pay-per-token model | Use the corresponding [system-provided model service](<../foundation_model_overview/02_Use_a_model.md#system-provided-model-services>) in `system.ai`, review its permissions, and re-create the settings you need. See [Discover and govern access to model services](<../govern_model_services.md>). |
| Azure Databricks-hosted provisioned throughput | Keep the existing provisioned throughput serving endpoint and create a [model service](<../model_services/_index.md>) that references it. Grant callers `EXECUTE` on the model service. |
| External provider | Create an [external model provider](<../create_model_provider_services/_index.md>) with your existing provider, credentials, exposed models, and callers. Query it directly, or create a model service for model-specific governance, in which case the model service's settings take precedence. |

### Step 3: Update your clients

After you configure the model service or external model provider, move each workload to Unity Gateway. Migrate the gateway URL and the personal access token (PAT) scope together.

**API and SDK clients**: For Azure Databricks-hosted models, change the base URL from `/serving-endpoints` to `/ai-gateway/mlflow/v1` and change the model from the endpoint name to the fully qualified model service name.

```python
from openai import OpenAI

client = OpenAI(
    api_key=token,
    base_url="https://<workspace-url>/ai-gateway/mlflow/v1",
)

response = client.chat.completions.create(
    model="<catalog>.<schema>.<model-service>",
    messages=[...],
)
```

For external models, query the model provider service by passing its name in a request header.

```python
from openai import OpenAI

client = OpenAI(
    api_key=token,
    base_url="https://<workspace-url>/ai-gateway/openai/v1",
    default_headers={
        "Databricks-Model-Provider-Service": "<catalog>.<schema>.<model-provider-service>"
    },
)

response = client.chat.completions.create(
    model="<provider-model-name>",
    messages=[...],
)
```

For more query options, see [Query model services](<../query_model_services.md>) and [Query external model providers (model provider services)](<../query_model_provider_services.md>).

**Authentication**: Unity Gateway supports both OAuth and PAT authentication. The PAT scope you need depends on the URL:

- **Workspace `/ai-gateway/` route**: Use the recommended, least-privilege `ai-gateway` scope.
- **Legacy regional `*.ai-gateway.*` host**: Use the broader `all-apis` scope.

Calling the legacy regional URL with an `ai-gateway`-scoped PAT returns `403: required scopes: all-apis`. Move the client to the workspace `/ai-gateway/` URL, use an `ai-gateway`-scoped PAT, and retry.

**`ai_query`**: Replace the legacy endpoint name with the corresponding Azure Databricks-provided model service in `system.ai`. The caller needs `EXECUTE` on that model service.

```sql
-- Legacy
SELECT ai_query('<legacy-endpoint-name>', 'Summarize: ' || text)
FROM my_table;
```

```sql
-- Unity Gateway
SELECT ai_query('system.ai.<model-name>', 'Summarize: ' || text)
FROM my_table;
```

`ai_query` supports system-provided model services, not custom model services. Only usage tracking applies. Service policies, inference tables, rate limits, and fallbacks don't apply to `ai_query` calls. See [`ai_query` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query).

**Coding agents**: Configure a supported coding agent to route through Unity Gateway instead of connecting directly to the model provider. Azure Databricks provides the Unity Gateway CLI (`ug`) for this setup. Installing it requires Python 3.12 or later and [`uv`](https://docs.astral.sh/uv/getting-started/installation/).

```bash
uv tool install git+https://github.com/databricks/unity-gateway
```

Launch a supported coding agent through Unity Gateway:

```bash
ug claude
ug codex
ug gemini
ug opencode
ug copilot
```

If you use your own provider credentials, first create an external model provider, then point the coding agent at it. The `--provider` option is supported for `ug claude` and `ug codex`.

```bash
ug claude --provider <catalog>.<schema>.<provider-service>
```

See [Get started with coding agents](<../coding_agent_quickstart.md>) and [Set up model capacity](<../coding_agent_bring_your_own_providers.md>).

### Step 4: Validate migrated traffic

Confirm that legacy traffic has stopped before you enable enforcement. Query the `system.serving.endpoint_usage` table for each legacy endpoint and check that its request count has dropped to zero and its last-request time is before your migration.

### Step 5: (Optional) Throttle legacy endpoints during a phased migration

To migrate gradually, set an individual legacy endpoint's [rate limit](<../rate_limits.md>) to `0` to stop new traffic to it while leaving other legacy endpoints active. Repeat steps 2 through 5 for each remaining workload.

### Step 6: Enable Enforce Unity Gateway

After all required traffic has migrated successfully, turn on the **Enforce Unity Gateway** setting to disable legacy endpoints for the workspace. See [Step 2: Enable Enforce Unity Gateway](#enable-enforce-unity-gateway) for what changes, how to enable the setting, and its limitations.

## Additional resources

- [AI governance with Unity Gateway](<../../28_AI_governance/ai_gateway.md>)
- [AI governance guide](<../../27_Unity_Catalog/ai_governance.md>)
- [Create and manage custom model services](<../model_services/_index.md>)
- [Govern external model providers (model provider services)](<../model_provider_services.md>)
