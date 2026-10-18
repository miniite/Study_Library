---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_lifecycle/07_7_Deploy_to_production"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Machine learning lifecycle - 7. Deploy to production

[← 6. Register, stage and test models](<06_6_Register_stage_and_test_models.md>) · [8. Monitor and retrain →](<08_8_Monitor_and_retrain.md>) · section 7/8 of [Machine learning lifecycle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Understand the end-to-end ML lifecycle on Databricks, from use-case scoping and data preparation through training, evaluation, staging, production deployment, and ongoing monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After staging validation, promote and deploy the model to production to generate predictions for real-world inputs. Azure Databricks supports two primary serving patterns:

- **Real-time serving**: Deploy the model as a low-latency REST endpoint using [Model Serving](<../model_serving/_index.md>) for use cases that require low-latency decisions, such as fraud interception at transaction time, live personalization, or dynamic pricing.
- **Batch inference**: [`ai_query`](<../../13_Develop_agents/ai_query/_index.md>) provides efficient batch inference for custom models deployed as [Model Serving endpoints](<../custom_models/_index.md>). You can also use custom code with Apache Spark UDFs ([example](<../images_etl_inference.md>)) or [`mlflow.pyfunc`](<../models/_index.md>) for batch inference. Batch pipelines write results to Delta tables for downstream applications, dashboards, or pipelines. This pattern handles daily forecasts, nightly recommendation refreshes, and other periodic jobs.

Both patterns use the same trained model artifact. Train once, and deploy to batch or real-time serving from the same registered version, with the same governance and lineage.

Genie Code can both generate code for deployment and [help to troubleshoot serving issues, explain endpoint behavior, and accelerate iteration when models must be updated or redeployed](<../model_serving_genie_code.md>).
