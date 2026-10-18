---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_capabilities/08_Open_source_support"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks data science and ML capabilities - Open source support

[← MLOps and governance](<07_MLOps_and_governance.md>) · [overview ↑](<_index.md>) · section 8/8 of [Azure Databricks data science and ML capabilities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Use Databricks for building, deploying, and monitoring machine learning models at scale across the full ML lifecycle.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides full support for the open-source ML ecosystem.

You can use any open-source ML framework on Azure Databricks: scikit-learn, XGBoost, LightGBM, PyTorch, TensorFlow, Hugging Face Transformers, Ray, and more. MLflow or your custom tools can store model artifacts in open formats that can be exported and run outside Azure Databricks.

[MLflow](https://mlflow.org/) is open-source, created by Azure Databricks and used by 10,000+ organizations. Your experiment tracking data, model artifacts, and pipeline definitions are stored in open formats.

Data and AI governance are built upon the open-source [Unity Catalog](https://unitycatalog.io/) APIs, and data storage is based upon the open [Delta Lake](https://delta.io/) format. Your feature data and training datasets remain in open, portable files.

## Additional resources

- [Machine learning on Azure Databricks](<../machine_learning.md>)
- [Core concepts for agent observability](<../../13_Develop_agents/core_concepts/_index.md>)
