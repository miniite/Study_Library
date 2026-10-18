---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_capabilities/05_Deploy_and_serve_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks data science and ML capabilities - Deploy and serve models

[← Track and manage experiments](<04_Track_and_manage_experiments.md>) · [Evaluate and monitor →](<06_Evaluate_and_monitor.md>) · section 5/8 of [Azure Databricks data science and ML capabilities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Use Databricks for building, deploying, and monitoring machine learning models at scale across the full ML lifecycle.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks supports both [batch inference](<../model_inference.md>) and [real-time serving](<../custom_models/_index.md>). Batch inference applies models efficiently to large datasets, whereas real-time serving provides models as low-latency API endpoints. [Genie Code](<../../11_Genie/ds_agent.md>) can both generate code for model deployment and [diagnose issues and performance for model serving endpoints](<../model_serving_genie_code.md>).

| Serving pattern | Features |
| --- | --- |
| Batch inference | - [`ai_query`](<../../13_Develop_agents/ai_query/_index.md>) provides efficient batch inference for custom models deployed as [Model Serving endpoints](<../custom_models/_index.md>). - You can also use custom code with Apache Spark UDFs ([example](<../images_etl_inference.md>)) or [`mlflow.pyfunc`](<../models/_index.md>) for batch inference. |
| Real-time serving | [Model Serving](<../model_serving/_index.md>) provides low-latency, high-uptime managed REST endpoints with serverless autoscaling. This supports CPU and GPU serving for any ML framework, and you can [use Genie to assess and troubleshoot serving endpoints](<../model_serving_genie_code.md>). |
| SQL-native inference | - [AI functions](<../../13_Develop_agents/ai_functions/_index.md>) provide SQL-accessible ML predictions for forecasting, anomaly detection, and driver analysis, with no Python or model deployment required. - For custom models, the AI function [`ai_query`](<../../13_Develop_agents/ai_query/_index.md>) provides efficient batch inference backed by [Model Serving endpoints](<../custom_models/_index.md>). |
