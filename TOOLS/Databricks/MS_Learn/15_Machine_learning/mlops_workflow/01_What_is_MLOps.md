---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mlops_workflow/01_What_is_MLOps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/mlops/mlops-workflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLOps workflows on Azure Databricks - What is MLOps?

[← overview](<_index.md>) · [General recommendations for MLOps →](<02_General_recommendations_for_MLOps.md>) · section 1/5 of [MLOps workflows on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn the recommended Databricks MLOps workflow to optimize performance and efficiency of your machine learning production systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/mlops/mlops-workflow](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/mlops/mlops-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLOps is a set of processes and automated steps for managing code, data, and models to improve performance, stability, and long-term efficiency of ML systems. It combines DevOps, DataOps, and ModelOps.

![MLOps on the Databricks platform-name.](<../../_media/mlops_data_intelligence_platform_f7011c_acbb7d.png>)

ML assets such as code, data, and models are developed in stages that progress from early development stages that do not have tight access limitations and are not rigorously tested, through an intermediate testing stage, to a final production stage that is tightly controlled. The Databricks platform lets you manage these assets on a single platform with unified access control. You can develop data applications and ML applications on the same platform, reducing the risks and delays associated with moving data around.
