---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_lifecycle/08_8_Monitor_and_retrain"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Machine learning lifecycle - 8. Monitor and retrain

[← 7. Deploy to production](<07_7_Deploy_to_production.md>) · [overview ↑](<_index.md>) · section 8/8 of [Machine learning lifecycle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Understand the end-to-end ML lifecycle on Databricks, from use-case scoping and data preparation through training, evaluation, staging, production deployment, and ongoing monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Production ML systems can degrade over time as user behavior shifts or data pipelines change. Continuously monitor your production data and model predictions:

- Log inputs and outputs from your deployed models. For real-time serving, [inference tables](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>) provide automatic logging without changes to your model code. For batch serving, your pipelines naturally read from and write to Delta tables managed by Unity Catalog.
- Feed these logs into [data quality monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>), which tracks data quality, feature drift, and prediction distribution over time. If you have ground truth or feedback data, you can join this data with serving logs to compute prediction quality metrics.
- Use the [monitoring UI](<../../27_Unity_Catalog/anomaly_detection/_index.md>) and [anomaly detection alerts](<../../27_Unity_Catalog/alerts.md>) to trigger escalation or retraining before quality noticeably degrades.

Learn more about production ML at [MLOps workflows on Azure Databricks](<../mlops_workflow/_index.md>).

## Additional resources

- [Azure Databricks data science and ML capabilities](<../ml_capabilities/_index.md>) - Azure Databricks capabilities at each stage of this lifecycle
- [MLOps workflows on Azure Databricks](<../mlops_workflow/_index.md>) - Production MLOps workflow reference
- [Manage model lifecycle in Unity Catalog](<../manage_model_lifecycle/_index.md>) - Model versioning and lifecycle management in Unity Catalog
