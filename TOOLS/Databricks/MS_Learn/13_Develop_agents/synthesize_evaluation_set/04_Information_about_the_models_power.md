---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/synthesize_evaluation_set/04_Information_about_the_models_power"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Synthesize evaluation sets - Information about the models powering synthetic data

[← How `num_evals` is used](<03_How_num_evals_is_used.md>) · [overview ↑](<_index.md>) · section 4/4 of [Synthesize evaluation sets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about how to synthesize evaluation sets from documents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-evaluation/synthesize-evaluation-set); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Synthetic data might use third-party services to evaluate your AI applications, including Azure OpenAI operated by Microsoft.
- For Azure OpenAI, Databricks has opted out of Abuse Monitoring so no prompts or responses are stored with Azure OpenAI.
- When cross-Geo processing is disabled, synthetic data generation processes content in the workspace's [Databricks Geo](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos). If no eligible in-Geo model is available, the request returns a geo-restriction error. When [cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing) is enabled, the synthetic data service can process content in other Geos.
- Disabling [Partner-powered AI features](<../../11_Genie/partner_powered.md>) prevents the synthetic data service from calling partner-powered models.
- Data sent to the synthetic data service is not used for any model training.
- Synthetic data is intended to help customers evaluate their agent applications, and the outputs should not be used to train, improve, or fine-tune an LLM.

## Limitation

You cannot create synthetic evaluation datasets in a workspace with [serverless egress control](<../../26_Security_compliance/network_policies.md>) enabled.
