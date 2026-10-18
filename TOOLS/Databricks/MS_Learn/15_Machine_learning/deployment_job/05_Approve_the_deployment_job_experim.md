---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/deployment_job/05_Approve_the_deployment_job_experim"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow 3 deployment jobs - Approve the deployment job (experimental)

[← Trigger the deployment job](<04_Trigger_the_deployment_job.md>) · [Example deployment jobs template notebooks →](<06_Example_deployment_jobs_template_n.md>) · section 5/6 of [MLflow 3 deployment jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - This article describes deployment jobs in MLflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job](https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides an experimental approval mechanism for deployment jobs, enabling a human-in-the-loop process for ML pipelines. After a deployment job has been triggered, metrics from the evaluation run appear on the model version page. After reviewing these metrics, an approver can approve the model version in the UI by clicking **Approve**. This feature uses Unity Catalog tags to determine whether the approval task should pass or fail. Approval tasks are identified by job task names that start with "approval" (case-insensitive), and will pass when the Unity Catalog tag is set to `Approved` (either through clicking the **Approval** button in the UI or when manually set).

Here's how the approval process works:

1. **Initial run**: The first run of the deployment job will **always** fail on an approval task because the model version has not been approved yet and thus does not have the required Unity Catalog tag.

![Initial run of the deployment job always fails on the approval task.](<../../_media/deployment_job_fails_098ddf_5192bb.png>)

2. **Approval evaluation**: The approver reviews the model version and its evaluation metrics, which are displayed on the model version page. This allows the approver to assess the quality and readiness of the model version.

![Review metrics for the model version.](<../../_media/model_version_review_metrics_cd0aca_cfd2e5.png>)

3. **Approval action**: If the approver deems the model version satisfactory, they click the **Approve** button in the deployment job sidebar section on the model version page.

![Approve button on the Model Version page in the deployment job sidebar.](<../../_media/deployment_job_approval_button_de7ee1_21160a.png>)

This action automatically repairs the job run and adds a Unity Catalog tag to the model version, where:

- The tag key matches the name of the approval task. For example, in the [example approval notebook](#approval-notebook), this is `Approval_Check`.
- The tag value is set to `Approved`.

4. **Job Continuation**: The repaired deployment job run automatically resumes from the approval task. This time, it passes because the required Unity Catalog tag is now present. It then proceeds to subsequent tasks, such as deployment.

### Required permissions

The following permissions are required to add Unity Catalog tags and trigger deployment jobs:

- APPLY TAG on the Unity Catalog model.
- CAN MANAGE RUN on the deployment job.

### Governed tags for advanced approvals

You can also further specify who has permission to approve and apply tags using a [governed tag policy](<../../27_Unity_Catalog/governed_tags/_index.md>) for a certain tag name. When you use a governed tag policy and specify `APPLY_TAG` permissions for a user or group, you can:

- Have multiple independent approval groups in a deployment job.
  - For example, you can have two separate tags for separate group approvals like: `Approval_Legal` and `Approval_Security` where you:
    - Create a governed tag policy, so only the Legal team can set the `Approval_Legal` tag.
    - Create an additional governed tag policy, so only the Security team can set the `Approval_Security` tag.
    - Have two approval tasks in your deployment job corresponding to Legal and Security approvals.
    - Grant both teams `APPLY_TAG` on the model so they can set the tag, but they can only approve their respective checks.
- Set a tag policy to prevent the model owner from approving the job to verify that there is a second person approval.
- Standardize approval checks across the metastore, catalog, and schema with tag policies and consistent tag names.

## View the deployment job status and activity log

Once deployment jobs have been triggered on model versions, the current status of those deployments can be viewed on the model page in the **Overview** tab. Below the status, you can see historical activity in the Activity log. The activity log is also shown on the model version page.

![View deployment job status and activity log.](<../../_media/deployment_job_status_activity_ff0421_552841.png>)

### Required permissions

The following permissions are required to view deployment jobs and the activity log (same as viewing the model):

- EXECUTE on the Unity Catalog model.
