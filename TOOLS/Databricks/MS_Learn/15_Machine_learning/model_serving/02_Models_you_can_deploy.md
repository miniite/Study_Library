---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving/02_Models_you_can_deploy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy models using Model Serving - Models you can deploy

[← What is Model Serving?](<01_What_is_Model_Serving.md>) · [Why use Model Serving? →](<03_Why_use_Model_Serving.md>) · section 2/5 of [Deploy models using Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about Model Serving and what it offers for ML and AI model deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model serving supports real time and batch inference for the following model types:

- [Custom models](<../custom_models/_index.md>). These are Python models packaged in the MLflow format. They can be registered either in Unity Catalog or in the workspace model registry. Examples include scikit-learn, XGBoost, PyTorch, and Hugging Face transformer models.
  - Agent serving is supported as a custom model. See [Deploy an agent for AI applications (Model Serving)](<../../13_Develop_agents/deploy_agent/_index.md>)
- [Foundation models](<../../12_Unity_Gateway/foundation_model_overview/_index.md>).
  - **Databricks-hosted foundation models** like Meta Llama. These models are available using [Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>). These models are curated foundation model architectures that support optimized inference. Base models, like Meta-Llama-3.3-70B-Instruct, GTE-Large, and Mistral-7B are available for immediate use with **pay-per-token** pricing, and workloads that require performance guarantees and fine-tuned model variants can be deployed with **provisioned throughput**.
  - **Foundation models hosted outside of Databricks** like GPT-4 from OpenAI. These models are accessible using [External models](<../../12_Unity_Gateway/external_models/_index.md>). The endpoints that serve these models can be centrally governed from Azure Databricks, so you can streamline the use and management of various LLM providers, such as OpenAI and Anthropic, within your organization.

Note

You can interact with supported large language models using the [AI Playground](<../../13_Develop_agents/ai_playground.md>). The AI Playground is a chat-like environment where you can test, prompt, and compare LLMs. This functionality is available in your Azure Databricks workspace.
