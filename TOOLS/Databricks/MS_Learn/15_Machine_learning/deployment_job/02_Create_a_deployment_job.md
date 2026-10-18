---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/deployment_job/02_Create_a_deployment_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow 3 deployment jobs - Create a deployment job

[← What are deployment jobs?](<01_What_are_deployment_jobs.md>) · [Connect the deployment job to a model →](<03_Connect_the_deployment_job_to_a_mo.md>) · section 2/6 of [MLflow 3 deployment jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - This article describes deployment jobs in MLflow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job](https://learn.microsoft.com/en-us/azure/databricks/mlflow/deployment-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deployment jobs allow you to manage a model version's lifecycle. To use deployment jobs, you first need model versions created in a registered model. See the
[MLflow 3 example notebooks](<../mlflow_3_install/03_Migrating_from_MLflow_2_x.md#example-notebooks>) for recommended approaches for training and registering models.

Databricks recommends that you set the **Run As** field to a service principal with minimal permissions. In addition, for the approval task, Databricks recommends that you [disable retries](<../../07_Data_Engineering/run_serverless_jobs/_index.md>) as the task is expected to fail at first. This prevents a longer wait and multiple error logs reported.

A deployment job must have two job parameters: `model_name` and `model_version`. Databricks also recommends setting the max concurrent run limit to 1 (the default) to prevent deployment race conditions.

There are two ways to create a deployment job: programmatically using a deployment notebook, or using the UI. In both cases, you need to provide each of your job tasks as a notebook.

### Create a deployment job programmatically using a notebook (recommended)

Using a deployment notebook to programmatically create the deployment job is recommended since it uses the Databricks SDK, and as such all configurations are easily set up with the source of truth being in the code. This method also allows you to easily deploy multiple jobs and other resources across multiple workspaces.

For the instructions below, a simple example template is used to set up the deployment job with basic evaluation, approval, and deployment tasks.

1. Create and register a Unity Catalog Model. For example, see the [MLflow 3 traditional ML workflow](<../mlflow3_ml_workflow.md>) example.
2. Create a notebook that defines the evaluation task. For example, import the [evaluation notebook for classic ML](#evaluation-notebook-classic) to evaluate the model created from the [Traditional ML](<../mlflow3_ml_workflow.md#example-notebook>) example. The [evaluation notebook for AI](#evaluation-notebook-genai) provides an example of evaluating an AI external model. **Update the REQUIRED items** as necessary. For other models, use this notebook as a template and customize it to evaluate your model as needed for your unique case.
3. Create a notebook that defines the approval task. For example, import the [approval notebook](#approval-notebook) to your workspace. More details on how this notebook works can be found in the [Approvals](#approval) section. You can also use this notebook as a template and update it to fit your needs.
4. Create a notebook that defines the deployment task. For example, import the [deployment notebook](#deployment-notebook) below to your workspace. You can also use this notebook as a template and update it to fit your needs.
5. Create a notebook that creates and orchestrates the deployment job. For example, import the [deployment job notebook](#deployment-job-notebook) to your workspace. This notebook creates the Databricks Job that becomes the deployment job. **Make sure to update the REQUIRED items** in the notebook to correctly define your job, using your Unity Catalog model and the appropriate tasks. You can also use this notebook as a template and update it to fit your needs. For example, you may want to include more tasks if you have a more complex rollout plan.
6. Run the deployment job notebook to create your deployment job.

### Create a deployment job using the Jobs UI

[Jobs](<../../07_Data_Engineering/jobs.md>) can also be created using the UI, instead of using the SDK in the template above. For each notebook task though, notebooks must still be created manually and saved somewhere in your workspace. For the instructions model, a simple deployment workflow, with evaluation, approval, and deployment tasks, is assumed. Customize the instructions by adding more tasks if you have a more complex deployment workflow.

1. Create and register a Unity Catalog Model. For example, see the [MLflow 3 traditional ML workflow](<../mlflow3_ml_workflow.md>) example.
2. Create a notebook that defines the evaluation task. For example, import the [evaluation notebook for classic ML](#evaluation-notebook-classic) to evaluate the model created from the [Traditional ML](<../mlflow3_ml_workflow.md#example-notebook>) example. The [evaluation notebook for AI](#evaluation-notebook-genai) provides an example of evaluating an AI external model. **Update the REQUIRED items** as necessary. For other models, use this notebook as a template and customize it to evaluate your model as needed for your unique case.
3. Create a notebook that defines the approval task. For example, import the [approval notebook](#approval-notebook) to your workspace. More details on how this notebook works can be found in the [Approvals](#approval) section. You can also use this notebook as a template and update it to fit your needs.
4. Create a notebook that defines the deployment task. For example, import the [deployment notebook](#deployment-notebook) below to your workspace. You can also use this notebook as a template and update it to fit your needs.
5. Create the deployment job in the Lakeflow Jobs UI:

   1. From the left navigation pane, click **+ New > Job** to create a new job.
   2. Configure each task. For example, for the deployment task:

      1. Task name: Deployment
      2. Type: Notebook
      3. Source: Workspace
      4. Path: `/Workspace/Users/<user.name@email.com>/deployment`
      5. Compute: Serverless

      For more information on configuration, see [Notebook tasks for jobs](<../../07_Data_Engineering/notebook.md>).
6. After you've finished creating each task, add your job parameters. On the right panel, click **Edit parameters**. Add `model_name` and `model_version`.

   - **Note**: A common mistake is to add these parameters as [task-level parameters](<../../07_Data_Engineering/task_parameters.md>). Be sure to add them as [job-level parameters](<../../07_Data_Engineering/job_parameters.md>) **using the right panel**.

Below is an example of creating the above template job using the UI:

![Deployment job created using the UI.](<../../_media/deployment_job_create_ui_971bf3_c11c63.png>)
