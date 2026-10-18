---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/ai_gateway_service_lineage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ai-gateway-service-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model service and provider lineage

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ai-gateway-service-lineage)

<!-- explainer:start -->
> **From Microsoft Learn** - Track lineage for model services and external model providers in Unity Catalog, including served models, fallbacks, and inference tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ai-gateway-service-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ai-gateway-service-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog captures lineage for [model services](<model_services/_index.md>) and [external model providers](<model_provider_services.md>) (model provider services) governed through [Unity Gateway](<../28_AI_governance/ai_gateway.md>). You can track the foundation models each service serves, its primary or fallback routing, and the downstream assets that consume the payload data. Lineage lets you:

- **Scope impact before deprecating a foundation model or service**: Identify downstream services or workloads affected before you deprecate a restricted foundation model or swap a model provider.
- **Track dependencies across data and AI assets**: Follow a service from the foundation models it serves to the inference table it logs payloads to, and on to the downstream workloads that consume the payload data.

## Requirements

- The model service or model provider service must be registered in a Unity Catalog metastore. See [Custom model services](<model_services/_index.md>) and [Model providers external to Databricks](<model_provider_services.md>).
- To view lineage for a service, you must have at least the `BROWSE` privilege on the parent catalog of the service, and the catalog must be accessible from the workspace. See [Workspace-catalog binding](<../27_Unity_Catalog/workspace_catalog_binding.md>).
- Lineage respects Unity Catalog permissions. Objects you do not have permission to view appear as masked nodes. For details, see [Permissions](<../27_Unity_Catalog/data_lineage/04_Permissions.md#permissions>).

Note

Unity Gateway is not supported on AWS GovCloud or Azure Government.

## What lineage is captured

Unity Catalog captures a service's dependencies from its *definition*: the objects it references when you create or update the service. Lineage distinguishes two directions, consistent with [table lineage](<../27_Unity_Catalog/data_lineage/_index.md>):

- **Upstream** dependencies are the objects a service depends on, such as a served foundation model.
- **Downstream** dependencies are the objects that depend on a service, such as an inference table.

The following table lists the lineage relationships captured for each service type.

| Service | Upstream | Downstream |
| --- | --- | --- |
| [Model service](<model_services/_index.md>) | The served foundation models, annotated as **PRIMARY** or **FALLBACK**. A served external model appears as its [external model provider](<model_provider_services.md>). | The [inference table](<inference_tables.md>) configured to log request payloads. |
| [External model provider](<model_provider_services.md>) (model provider service) | None. Judge model services from guardrail policies are not covered here. | Each model service configured to route to the provider, and the inference table configured to log request payloads. |

Lineage is reciprocal: a served foundation model shows the model service as a downstream consumer on the foundation model's own **Lineage** tab, and an inference table shows the service as an upstream producer.

## View service lineage in Catalog Explorer

To view lineage for a model service or model provider service:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the service, then click its name.
3. Select the **Lineage** tab. The tab lists the service's upstream and downstream lineage, with the following columns:
   - **Name**: The name of the related object.
   - **Direction**: Whether the object is **Upstream** or **Downstream** of the service.
   - **Type**: The type of the related object, such as **Model**, **Model provider service**, or **Table**.
   - **Last activity**: When the lineage relationship was last captured.
4. To narrow the list, enter a name in **Filter lineage**, or filter by direction, object type, workspace, and time range.

The following example shows the **Lineage** tab for the `main.ai_lineage_demo.customer_support_endpoint` model service. The upstream assets include the `databricks-claude-opus-4-8` and `databricks-kimi-k3-neo` foundation models, and the `anthropic` model provider service it serves. The downstream asset is the `customer_support_endpoint_payload` inference table that logs its request payloads.

![Lineage tab for a model service, showing upstream models and a downstream inference table](<../_media/ai_gateway_service_lineage_tab_07d778_41c714.png>)

## View the lineage graph

The lineage graph renders services and their related objects as connected nodes, so you can explore multi-hop dependencies visually.

1. On the service's **Lineage** tab, click **See lineage graph**.
2. Click the ![Plus Sign Icon](<../_media/plus_sign_icon_39b414_f000f0.png>) icon on a node to expand its connections.
3. For a model service, the edges to the foundation models or model provider services it serves are labeled **PRIMARY** or **FALLBACK**. Click a node to navigate to the object or explore its lineage.

By default, the graph shows lineage across all workspaces attached to the metastore. Use the time-range filter in the graph toolbar to distinguish active dependencies from stale ones. To limit the results to the current workspace, select a node and then select **Only this workspace** in the **Lineage details** panel.

The following example shows the graph accessed from the `main.ai_lineage_demo.customer_support_endpoint` model service. The `anthropic` model provider service fans out to three model services, so a single view shows every service that a change to that provider would affect. Before you deprecate a foundation model or restrict access to a service, use the lineage graph to:

- **Find every affected service in one view**: See all model services that serve a given model or provider, instead of checking each service one by one.
- **Identify which services would break from those that degrade**: The **PRIMARY** and **FALLBACK** edge labels show which services fail if you remove a model and which fall back to another, so you can prioritize migration.
- **Reach the right owners**: Each node shows its owner, so you know who to notify. Click a node to open the object in Catalog Explorer.



Because a service's inference table carries its own lineage, you can expand it downstream to follow where the logged request and response payloads flow. In the following example, the `customer_support_endpoint_payload` table feeds the `payload_analysis` view and its downstream consumers. See [table lineage](<../27_Unity_Catalog/data_lineage/_index.md>).



## Limitations

Service lineage captures only the dependencies in a service's definition. Unity Catalog does not capture the workloads and agents that call a service at runtime, or the data they access through it. The [limitations that apply to all Unity Catalog lineage](<../27_Unity_Catalog/data_lineage/05_Limitations.md#limitations>) also apply.

## Additional resources

- [Lineage in Unity Catalog](<../27_Unity_Catalog/data_lineage/_index.md>)
- [Custom model services](<model_services/_index.md>)
- [Model providers external to Databricks](<model_provider_services.md>)
- [Log requests and responses to inference tables](<inference_tables.md>)
