---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/deployment_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow 3 deployment jobs

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes deployment jobs in MLflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job](https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Note

Deployment jobs do not need to be used with MLflow 3 clients or model tracking, and can be enabled on older, existing models in Unity Catalog. However, it is recommended to use MLflow 3.

This article describes how to use MLflow deployment jobs as part of your machine learning workflow to manage the full lifecycle of ML models.

## Sections (read in order)

1. [What are deployment jobs?](<01_What_are_deployment_jobs.md>)
2. [Create a deployment job](<02_Create_a_deployment_job.md>)
3. [Connect the deployment job to a model](<03_Connect_the_deployment_job_to_a_mo.md>)
4. [Trigger the deployment job](<04_Trigger_the_deployment_job.md>)
5. [Approve the deployment job (experimental)](<05_Approve_the_deployment_job_experim.md>)
6. [Example deployment jobs template notebooks](<06_Example_deployment_jobs_template_n.md>)
