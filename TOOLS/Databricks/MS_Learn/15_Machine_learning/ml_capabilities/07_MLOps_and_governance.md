---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_capabilities/07_MLOps_and_governance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks data science and ML capabilities - MLOps and governance

[← Evaluate and monitor](<06_Evaluate_and_monitor.md>) · [Open source support →](<08_Open_source_support.md>) · section 7/8 of [Azure Databricks data science and ML capabilities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Use Databricks for building, deploying, and monitoring machine learning models at scale across the full ML lifecycle.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides a full suite of tools for ML operations (MLOps) and governance. [MLOps Stacks](<../mlops_stacks.md>) provides templates for enabling automated, repeatable promotion from development to production using infrastructure-as-code. Data, features, models, and endpoints are fully governed by [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) and [AI Gateway](<../../28_AI_governance/ai_gateway.md>).

| Category | Features |
| --- | --- |
| CI/CD for ML | [MLOps Stacks](<../mlops_stacks.md>), built on [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>), provides code-based management and deployment of ML infrastructure and workflows. This includes CI/CD templates for automating training, evaluation, and deployment. |
| Workflow orchestration | [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) orchestrates multi-step ML workflows as scheduled or triggered pipelines. |
| Data and model asset governance | [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) provides unified governance for data, features, and registered models. Fine-grained access controls, lineage tracking, and audit logs apply to all assets. |
| Model endpoint governance | [AI Gateway](<../../28_AI_governance/ai_gateway.md>) provides centralized governance and monitoring for model endpoints, including rate limits, usage tracking, and payload logging. |
