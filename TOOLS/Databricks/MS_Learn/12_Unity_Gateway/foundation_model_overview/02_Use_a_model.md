---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/foundation_model_overview/02_Use_a_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks-hosted inference - Use a model

[← Models available through Databricks](<01_Models_available_through_Databrick.md>) · [overview ↑](<_index.md>) · section 2/2 of [Databricks-hosted inference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Run inference through Unity Gateway on Databricks-hosted models. Choose a frontier proprietary or open-weight model and serving capacity for your workload.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-overview](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Your task | How to use the models |
| --- | --- |
| Build an application or agent | Call a model through the Unity Gateway API. [System-provided model services](#system-provided-model-services) in `system.ai` let you start without creating a custom model service. See [Query models](<../query_model_services.md>). |
| Apply AI to your data | Use `ai_query` to send prompts to a supported model from SQL, notebooks, or batch pipelines. See [Use ai\_query](<../../13_Develop_agents/ai_query/_index.md>). |
| Use a coding agent | Connect your coding agent to models through Unity Gateway. See [Supported coding agents](<../coding_agent_supported_agents.md>). |

Supported models and model identifiers vary by interface. See the linked guides for requirements and examples.

### System-provided model services

Azure Databricks provides ready-to-use, pay-per-token [model services](<../concepts.md#model-service>) in `system.ai`, such as `system.ai.claude-opus-5`. New services are added as foundation models become available.

- A system user owns them, and you cannot delete them.
- By default, only metastore administrators can modify them. A metastore administrator can delegate management by granting the `MANAGE` privilege.

To restrict access, see [Discover and govern access to model services](<../govern_model_services.md>).

### Choose serving capacity

| Option | Recommended for | How it works |
| --- | --- | --- |
| Pay-per-token | Workloads with variable or intermittent usage. | Pay for the tokens you use without provisioning dedicated serving capacity. |
| [On-demand provisioned throughput](<../deploy_prov_throughput_foundation_model_apis.md>) | Workloads that need dedicated capacity with flexibility to adjust it as requirements change. | Pay for allocated capacity with no term commitment. |

Unity Gateway model services can route to provisioned-throughput destinations. See each option's documentation for eligible models and setup requirements.

For batch inference with `ai_query`, use the [AI Functions guidance](<../../13_Develop_agents/ai_functions/_index.md>) to select supported models and serving options. Model and regional support vary by serving option.

## Connect other model providers

You can also use Unity Gateway with your own model provider account. Connect the [model provider](<../concepts.md#model-provider>) and govern access using your organization's credentials.

See [Connect an external model provider](<../create_model_provider_services/_index.md>).

## Related information

- [Model availability by region](<../model_region_availability.md>).
- [Model specifications](<../supported_models/_index.md>).
- [Applicable model terms](<../acceptable_use_models.md>).
- [Model Serving endpoints (legacy)](<../foundation_model_endpoints_legacy.md>).
