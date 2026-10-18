---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving/03_Why_use_Model_Serving"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy models using Model Serving - Why use Model Serving?

[← Models you can deploy](<02_Models_you_can_deploy.md>) · [Requirements →](<04_Requirements.md>) · section 3/5 of [Deploy models using Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about Model Serving and what it offers for ML and AI model deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Deploy and query any models**: Model Serving provides a unified interface that so you can manage all models in one location and query them with a single API, regardless of whether they are hosted on Databricks or externally. This approach simplifies the process of experimenting with, customizing, and deploying models in production across various clouds and providers.
- **Securely customize models with your private data**: Built on a Data + AI Platform, Model Serving simplifies the integration of features and embeddings into models through native integration with the [Databricks Feature Store](<../feature_store/_index.md>) and [AI Search](<../../13_Develop_agents/ai_search/_index.md>). For even more improved accuracy and contextual understanding, models can be fine-tuned with proprietary data and deployed effortlessly on Model Serving.
- **Govern and monitor models**: The Serving UI allows you to centrally manage all model endpoints in one place, including those that are externally hosted. You can manage permissions, track and set usage limits and monitor the quality of all types of models using [AI Gateway](<../../28_AI_governance/ai_gateway.md>). This enables you to democratize access to SaaS and open LLMs within your organization while ensuring appropriate guardrails are in place.
- **Reduce cost with optimized inference and fast scaling**: Databricks has implemented a range of optimizations to ensure you get the best throughput and latency for large models. The endpoints automatically scale up or down to meet demand changes, saving infrastructure costs while optimizing latency performance. [Monitor model serving costs](<../../25_Administration/model_serving_cost.md>).
  - For workloads that are latency sensitive or involve a high number of queries per second, see [Optimize Model Serving endpoints for production](<../production_optimization/_index.md>) for comprehensive optimization strategies. Reach out to your Databricks account team to ensure your workspace is enabled for high scalability.

- **Bring reliability and security to Model Serving**: Model Serving is designed for high-availability, low-latency production use and can support over 25K queries per second with an overhead latency of less than 50 ms. The serving workloads are protected by multiple layers of security, ensuring a secure and reliable environment for even the most sensitive tasks. You can control network access to Model Serving endpoints by configuring network policies. See [Manage network policies for serverless egress control](<../../26_Security_compliance/manage_network_policies/_index.md>).

Note

Model Serving does not provide security patches to existing model images because of the risk of destabilization to production deployments. A new model image created from a new model version will contain the latest patches. Reach out to your Databricks account team for more information.
