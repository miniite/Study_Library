---
id: "TOOLS/Databricks/MS_Learn/23_Developers/workspace_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create and deploy a bundle in the workspace

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and deploy Declarative Automation Bundles in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To help you get started using Declarative Automation Bundles in the workspace, this tutorial walks you through creating a bundle with a job, deploying it, and running the job in the bundle - all from the workspace.

For requirements for using bundles in the workspace, see [Declarative Automation Bundles in the workspace requirements](<workspace.md#requirements>).

For more information about bundles, see [What are Declarative Automation Bundles?](<bundles_ac2b9f.md>).

## Create a bundle

First, create a bundle in the Databricks workspace:

1. Navigate to the Git folder where you want to create your bundle.

   Tip

   If you have previously opened the Git folder in the editor in the workspace, it appears as a space. See [Spaces](<../05_Workspace_UI/workspace_browser.md#context>).
2. Click the **Create** button, then click **Bundle**. Alternatively, right click on the Git folder or its associated kebab in the workspace tree and click **Create** > **Bundle**:

   ![Create a bundle](<../_media/create_7b2b9a_fd65b7.png>)
3. In the **Create a bundle** dialog, give the bundle a name, such as *totally-awesome-bundle*. The bundle name can only contain letters, numbers, dashes, and underscores. Select **Empty project** then click **Next** .

   ![Create new bundle dialog](<../_media/create_dialog_b98c75_8f2521.png>)

This creates an initial bundle in the Git folder, which includes a `.gitignore` Git configuration file and the required Declarative Automation Bundles `databricks.yml` file. The `databricks.yml` file contains the main configuration for the bundle. For details, see [Declarative Automation Bundles configuration](<settings_e2ab5f/_index.md>).

![New bundle](<../_media/new_bundle_ff4958_40c219.png>)

## Add a notebook

Next, add a notebook to your bundle. The notebook in the following example prints “Hello World!”.

1. Click the **Add notebook** bundle project tile. Alternatively, click the kebab for the bundle in the table of contents, and then click **Create** > **Notebook**.
2. Rename the notebook to *helloworld*.
3. Set the language of the notebook to Python and paste the following into the cell of the notebook:

   ```python
   print("Hello World!")
   ```

## Define a job

Now define a job that runs the notebook.

1. Click the deployment icon for the bundle to switch to the **Deployments** panel.

   ![Deployments panel icon](<../_media/deployment_icon_fb974c_cf6941.png>)
2. In the **Bundle resources** section, click **Add**, then **New job definition**.

   ![Create job definition](<../_media/job_definition_060750_32df22.png>)
3. Type *run-notebook* into the **Job name** field of the **Add job to existing bundle** dialog. Click **Add and deploy**.
4. A **Deploy to dev** confirmation dialog appears with information about the job resource that will be created in the dev target workspace. Click **Deploy**.
5. Navigate back to the bundle's files by clicking the folder icon above the deployments icon. A job resource `run-notebook.job.yml` was created with basic YAML for the job and some additional commented-out example job task YAML.
6. Add a notebook task to the job definition. Replace the example YAML in the `run-notebook.job.yml` file with the following:

   ```yaml
   resources:
     jobs:
       run_notebook:
         name: run-notebook
         queue:
           enabled: true
         tasks:
           - task_key: my-notebook-task
             notebook_task:
               notebook_path: ../helloworld.ipynb
   ```

   ![Job notebook task configuration YAML](<../_media/job_notebook_81b89b_31157f.png>)

For details about defining a job in YAML, see [job](<resources/_index.md>). For YAML syntax for other supported job task types, see [Add tasks to jobs in Declarative Automation Bundles](<job_task_types.md>).

## Deploy the bundle

Next, deploy the bundle and run the job that contains the `helloworld` notebook task.

1. In the **Deployments** pane for the bundle under **Targets**, click the dropdown to select the `dev` target workspace if it is not already selected. Target workspaces are defined in the `targets` mapping of the bundle’s `databricks.yml`. See [Declarative Automation Bundles deployment modes](<deployment_modes.md>).

   ![Choose target deployment](<../_media/target_deployment_c2ac38_12a946.png>)
2. Click the **Deploy** button. The bundle is validated and details of the validation appear in a dialog.
3. Review the deployment details in this **Deploy to dev** confirmation dialog, then click **Deploy**.

   ![Deploy to dev dialog](<../_media/dev_deploy_1c4db9_dcb631.png>)

   Important

   Deploying bundles and running bundle resources executes code as the current user. Make sure that you trust the code in the bundle, including YAML, which can contain configuration settings that run commands.

The status of the deployment is output to the **Project output** window.

## Run the job

Deployed bundle resources are listed under **Bundle resources**. Click the play icon associated with the job resource to run it.

![List deployed resources](<../_media/deployed_resources_d4c6fe_3c5713.png>)

Navigate to **Job runs** from the left navigation bar to see the bundle run. The name of the bundle job run is prefixed, for example `[dev someone] run-notebook`.

## Additional resources

- [Add an existing resource to a bundle](<workspace_author/_index.md>)
- [Collaborate, review, and deploy to production](<workspace_deploy.md#share>)
