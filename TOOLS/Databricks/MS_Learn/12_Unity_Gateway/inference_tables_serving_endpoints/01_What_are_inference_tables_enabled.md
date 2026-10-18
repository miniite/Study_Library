---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables_serving_endpoints/01_What_are_inference_tables_enabled"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses for serving endpoints (legacy) - What are inference tables enabled by AI Gateway (legacy)?

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/8 of [Log requests and responses for serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Log requests and responses from model serving endpoints to inference tables to monitor model quality, debug production issues, and build training data (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Inference tables enabled by AI Gateway (legacy) simplify monitoring and diagnostics for models by continuously logging serving request inputs and responses (predictions) from Model Serving endpoints and saving them into a Delta table in Unity Catalog. You can then use all of the capabilities of the Databricks platform, such as Databricks SQL queries and notebooks to monitor, debug, and optimize your models.

You can enable inference tables on existing or newly created model serving endpoint, and requests to that endpoint are then automatically logged to a table in Unity Catalog.

Some common applications for inference tables are the following:

- Create a training corpus. By joining inference tables with ground truth labels, you can create a training corpus that you can use to retrain or fine-tune and improve your model. Using Lakeflow Jobs, you can set up a continuous feedback loop and automate re-training.
- Monitor data and model quality. You can continuously monitor your model performance and data drift using data profiling, which automatically generates data and model quality dashboards that you can share with stakeholders. Additionally, you can enable alerts to know when you need to retrain your model based on shifts in incoming data or reductions in model performance.
- Debug production issues. Inference tables log data like HTTP status codes, request and response JSON code, model run times, and [traces output](<../../13_Develop_agents/observe_with_traces.md>) during model run times. You can use this performance data for debugging purposes. You can also use the historical data in inference tables to compare model performance on historical requests.
- Monitor deployed agents. Inference tables can also store MLflow traces for agents helping you debug issues and monitor performance.
