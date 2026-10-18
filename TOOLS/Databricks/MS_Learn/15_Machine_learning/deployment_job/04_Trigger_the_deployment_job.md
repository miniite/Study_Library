---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/deployment_job/04_Trigger_the_deployment_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow 3 deployment jobs - Trigger the deployment job

[← Connect the deployment job to a model](<03_Connect_the_deployment_job_to_a_mo.md>) · [Approve the deployment job (experimental) →](<05_Approve_the_deployment_job_experim.md>) · section 4/6 of [MLflow 3 deployment jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - This article describes deployment jobs in MLflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job](https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The deployment job will be automatically triggered on any new model versions that are created, and it can also be manually triggered on both existing and previously deployed versions on the model version page by clicking **Start deployment job**.

![Start deployment job from the model version page.](<../../_media/start_deployment_job_fe5da6_01a66a.png>)

The job can also be triggered directly from the Jobs UI or API. The appropriate model name and version need to be specified in the job parameters.

### Required permissions

The following permissions are required to trigger deployment jobs:

- To manually trigger or repair the deployment job using the model version UI, the user must have CAN MANAGE RUN or higher ACLs on the deployment job (same ACLs necessary to trigger a job using the Jobs UI).
- Because the job automatically triggers when a new version is created and uses the model owner's credentials, the model owner needs to have CAN MANAGE RUN or higher ACLs on the deployment job.
