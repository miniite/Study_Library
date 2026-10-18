---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_capabilities/06_Evaluate_and_monitor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks data science and ML capabilities - Evaluate and monitor

[← Deploy and serve models](<05_Deploy_and_serve_models.md>) · [MLOps and governance →](<07_MLOps_and_governance.md>) · section 6/8 of [Azure Databricks data science and ML capabilities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Use Databricks for building, deploying, and monitoring machine learning models at scale across the full ML lifecycle.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides flexible evaluation for training and continuous monitoring for production. Real-time serving logs to inference tables governed in [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>), and [data quality monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>) provides monitoring with custom metrics, dashboards, and alerts.

| Category | Features |
| --- | --- |
| Evaluation | - [MLflow ML evaluation](https://mlflow.org/docs/latest/ml/evaluation/) can be used to define metrics to log to MLflow, or [MLflow tracking](<../mlflow/_index.md>) can log metrics computed using your custom framework. - [Genie Code](<../../11_Genie/ds_agent.md>) can assist in selecting evaluation metrics and writing evaluation code. |
| Prediction logging | [Inference Tables](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>) log serving requests and responses, enabling monitoring, analytics, and training set construction. |
| Monitoring and alerts | - [Data quality monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>) tracks data quality, drift, and custom metrics, with built-in anomaly detection and data profiling. - Data quality monitoring provides a [monitoring UI](<../../27_Unity_Catalog/anomaly_detection/_index.md>), and you can build [custom dashboards](<../../16_Business_intelligence/dashboards.md>) from monitoring tables. - You can [set alerts for anomaly detection](<../../27_Unity_Catalog/alerts.md>) to escalate incidents quickly. |
