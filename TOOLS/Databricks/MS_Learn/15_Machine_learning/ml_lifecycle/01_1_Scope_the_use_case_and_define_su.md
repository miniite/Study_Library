---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_lifecycle/01_1_Scope_the_use_case_and_define_su"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Machine learning lifecycle - 1. Scope the use case and define success

[← overview](<_index.md>) · [2. Explore and understand the data →](<02_2_Explore_and_understand_the_data.md>) · section 1/8 of [Machine learning lifecycle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Understand the end-to-end ML lifecycle on Databricks, from use-case scoping and data preparation through training, evaluation, staging, production deployment, and ongoing monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before building anything, align on what the model needs to do and how you will know it is working.

- What is the prediction target, and what class of ML problem does that imply: classification, regression, forecasting, recommendation, ranking, anomaly detection, or something else?
- What input data is available, and is it sufficient to learn the target pattern?
- What metrics define success: accuracy, AUC, precision at K, or business KPIs?
- What are the serving and production requirements: latency, throughput, and data freshness?
- Which stakeholders must sign off on production deployments? What are their requirements around explainability?

The preceding requirements do not dictate the specific ML method. You might begin modeling with a simpler approach like gradient boosted trees, and later decide that more powerful deep learning methods are needed.
