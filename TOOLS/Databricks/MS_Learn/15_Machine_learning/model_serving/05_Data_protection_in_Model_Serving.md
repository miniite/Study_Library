---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving/05_Data_protection_in_Model_Serving"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy models using Model Serving - Data protection in Model Serving

[← Requirements](<04_Requirements.md>) · [overview ↑](<_index.md>) · section 5/5 of [Deploy models using Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about Model Serving and what it offers for ML and AI model deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks takes data security seriously. Databricks understands the importance of the data you analyze using Model Serving, and implements the following security controls to protect your data.

- Every customer request to Model Serving is logically isolated, authenticated, and authorized.
- Model Serving encrypts all data at rest (AES-256) and in transit (TLS 1.2+).

For all paid accounts, Model Serving does not use user inputs submitted to the service or outputs from the service to train any models or improve any Databricks services.

Foundation Model APIs is a [Databricks Designated Service](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services), meaning it adheres to data residency boundaries as implemented by [Databricks Geos](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos).

### Data retention

For all Model Serving workloads, Databricks retains container build logs for up to thirty (30) days and metrics data for up to fourteen (14) days.

For Databricks Foundation Model APIs, as part of providing the service, Databricks may temporarily process and store inputs and outputs for the purposes of preventing, detecting, and mitigating abuse or harmful uses. Your inputs and outputs are isolated from those of other customers, stored in the same region as your workspace for up to thirty (30) days, and only accessible for detecting and responding to security or abuse concerns.

#### Partner model provider data retention

Partner model providers may retain data for safety purposes. This retention relies on automated scanning prior to any limited human review.

##### Anthropic data retention

For Anthropic's Fable 5 and future Mythos-class models, all customers are subject to data retention for safety purposes, as described in Anthropic's [data retention practices](https://support.claude.com/en/articles/15425996-data-retention-practices-for-mythos-class-models).

## Additional resources

- [Get started querying LLMs on Databricks](<../llm_serving_intro.md>).
- [Tutorial: Deploy and query a custom model](<../model_serving_intro.md>)
- [Tutorial: Create external model endpoints to query OpenAI models](<../external_models_tutorial/_index.md>)
- [Develop agents on Azure Databricks](<../../13_Develop_agents/agents.md>)
- [Transform unstructured data using AI Functions](<../../13_Develop_agents/ai_functions/_index.md>)
- [Migrate to Model Serving](<../migrate_model_serving.md>)
