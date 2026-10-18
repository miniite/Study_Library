---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/deployment_job/01_What_are_deployment_jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow 3 deployment jobs - What are deployment jobs?

[← overview](<_index.md>) · [Create a deployment job →](<02_Create_a_deployment_job.md>) · section 1/6 of [MLflow 3 deployment jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - This article describes deployment jobs in MLflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job](https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deployment jobs allow you to automate tasks like evaluation, approval, and deployment whenever a new model version is created, integrating seamlessly with Unity Catalog models and Lakeflow Jobs. These jobs simplify the setup of model deployment pipelines, incorporate human-in-the-loop approvals, and provide governed workflows with clear visibility into progress and historical context for each model version.

With deployment jobs, the process is fully automated; they [trigger automatically](#trigger-job) whenever a new model version is created, displaying the deployment job run status directly on the model and model version pages. Historical information about each deployment job run is conveniently tracked in the [activity log](#view-status), ensuring transparency and ease of management.

### Integration with MLflow 3 Model Tracking

Databricks recommends using MLflow 3 Tracking to register models and perform evaluation in the deployment job. The new client will automatically log metrics from the evaluation portion of the deployment job, which will be visible in the Unity Catalog model version UI. This will allow users to use the centralized metrics, parameters, and traces on the model version page to make informed decisions about when to progress the model further in the deployment job lifecycle.

### Integration with Unity Catalog CREATE MODEL VERSION ACL

Deployment jobs integrate naturally with the newly released [Unity Catalog Create Model Version ACL](<../../27_Unity_Catalog/privileges_reference/_index.md>) to complete your MLOps story. Specifically, a user can be granted the CREATE MODEL VERSION ACL to register new model versions to the model. Once the user deems a model good enough for production, they will register this version to the Unity Catalog model, which will kick off the deployment job to automatically evaluate the model. At this point, an approver can manually approve this version to be deployed or reject it.

Important

The deployment job will auto-trigger using the model owner's credentials. This means that giving a user `CREATE MODEL VERSION` permission on the Unity Catalog model allows the user to execute arbitrary code as part of the job. For this reason, Databricks recommends that you set up the deployment job using a service principal with minimal permissions to prevent privilege escalation.

### Deployment jobs examples

Below are some examples of deployment jobs that reflect common use cases. Note that these are only examples, and can be customized as necessary.

A simple example deployment job consists of 3 steps: evaluation, approval, and deployment. Evaluation calls `mlflow.evaluate` to produce validation metrics on the inputted model version. Approval allows a privileged user to determine if these metrics are satisfactory and if so, approve the model. Finally, Deployment deploys the model version to a Databricks Model Serving endpoint.

The image below shows the Lakeflow Jobs tasks that make up this simple deployment job consisting of evaluation, approval, and deployment tasks:

![A simple deployment job consisting of evaluation, approval, and deployment tasks.](<../../_media/simple_deployment_job_4b7cc5_aa0e56.png>)

You can also create a more complex deployment job. For example, you might want to do a staged rollout with a metrics collection step as part of the workflow. To create this deployment job, you could add additional tasks after the approval task to deploy the model to 1%, deploy the model to 10%, collect and check metrics, decide whether to proceed or rollback, and finally either deploy model to 100% or rollback the model. The image below shows what this more complex deployment job might look like:


