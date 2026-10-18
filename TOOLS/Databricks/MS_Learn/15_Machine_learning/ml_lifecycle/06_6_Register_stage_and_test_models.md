---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_lifecycle/06_6_Register_stage_and_test_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Machine learning lifecycle - 6. Register, stage and test models

[← 5. Evaluate](<05_5_Evaluate.md>) · [7. Deploy to production →](<07_7_Deploy_to_production.md>) · section 6/8 of [Machine learning lifecycle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Understand the end-to-end ML lifecycle on Databricks, from use-case scoping and data preparation through training, evaluation, staging, production deployment, and ongoing monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After training an ML model or pipeline, register it to the [MLflow Model Registry in Unity Catalog](<../manage_model_lifecycle/_index.md>) to simplify governance and management as you promote the model toward production. A registered model has versions, each of which links to the original training run that produced it. Model versions enable safe deployment workflows: you can test a new version in staging before promoting it to production, roll back to a previous version if quality degrades, and maintain a complete audit trail of what was deployed and when.

Before a new model version serves production traffic, test the version in staging under realistic conditions:

- [Label the candidate model version with aliases](<../manage_model_lifecycle/_index.md>) (`Staging`, `Production`) to signal lifecycle state without renaming artifacts.
- Run integration tests against staging infrastructure: confirm the serving endpoint starts, latency meets requirements, and outputs are well-formed.
- Perform A/B or shadow tests on production data to validate performance before full cutover.
- Collect stakeholder sign-off based on evaluation results.

This description oversimplifies deployment practices and ML operations (MLOps). Learn more details about MLOps at [MLOps workflows on Azure Databricks](<../mlops_workflow/_index.md>).
