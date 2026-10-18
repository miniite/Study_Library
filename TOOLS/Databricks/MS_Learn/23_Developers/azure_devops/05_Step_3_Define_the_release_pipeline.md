---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_devops/05_Step_3_Define_the_release_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous integration and delivery on Azure Databricks using Azure DevOps - Step 3: Define the release pipeline

[← Step 2: Define the build pipeline](<04_Step_2_Define_the_build_pipeline.md>) · [Step 4: Run the build and release pipelines →](<06_Step_4_Run_the_build_and_release_p.md>) · section 5/6 of [Continuous integration and delivery on Azure Databricks using Azure DevOps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use Azure DevOps to enable CI/CD for Azure Databricks projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/azure-devops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The release pipeline deploys the build artifacts from the build pipeline to an Azure Databricks environment. Separating the release pipeline in this step from the build pipeline in the preceding steps allows you to create a build without deploying it or to deploy artifacts from multiple builds simultaneously.

1. In your Azure DevOps project, on the **Pipelines** menu in the sidebar, click **Releases**.

   ![Azure DevOps Releases](<../../_media/ci_cd_releases_79c07d_dc3bef.png>)
2. Click **New > New release pipeline**. (If you already have pipelines, click **New pipeline** instead.)
3. On the side of the screen is a list of featured templates for common deployment patterns. For this example release pipeline, click ![Empty job](<../../_media/empty_job_967755_4e98c3.png>).

   ![Azure DevOps release pipeline 1](<../../_media/release_pipeline_1_d78799_71912a.png>)
4. In the **Artifacts** box on the side of the screen, click ![Add](<../../_media/plus_add_034161_fed0bb.png>). In the **Add an artifact** pane, for **Source (build pipeline)**, select the build pipeline that you created earlier. Then click **Add**.

   ![Azure DevOps release pipeline 2](<../../_media/release_pipeline_add_artifact_caf6ab_60a4e3.png>)
5. You can configure how the pipeline is triggered by clicking ![Lightning bolt icon](<../../_media/lightning_bolt_2a9e07_3a85fa.png>) to display triggering options on the side of the screen. If you want a release to be initiated automatically based on build artifact availability or after a pull request workflow, enable the appropriate trigger. For now, in this example, in the last step of this article you manually trigger the build pipeline and then the release pipeline.

   ![Azure DevOps release pipeline stage 1](<../../_media/release_pipeline_stage_1_794d0f_54caf9.png>)
6. Click **Save > OK**.

### Step 3.1: Define environment variables for the release pipeline

This example's release pipeline relies on the following environment variables, which you can add by clicking **Add** in the **Pipeline variables** section on the **Variables** tab, with a **Scope** of **Stage 1**:

- `BUNDLE_TARGET`, which should match the `target` name in your `databricks.yml` file. In this article's example, this is `dev`.
- `DATABRICKS_HOST`, which represents the [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-instance-names-urls-and-ids>) of your Azure Databricks workspace, beginning with `https://`, for example `https://adb-<workspace-id>.<random-number>.azuredatabricks.net`. Do not include the trailing `/` after `.net`.
- `DATABRICKS_CLIENT_ID`, which represents the application ID for the Microsoft Entra ID service principal.
- `DATABRICKS_CLIENT_SECRET`, which represents the Azure Databricks OAuth secret for the Microsoft Entra ID service principal.

### Step 3.2: Configure the release agent for the release pipeline

1. Click the **1 job, 0 task** link within the **Stage 1** object.

   ![Azure DevOps release pipeline add stage](<../../_media/stage_button_653e22_102b6f.png>)
2. On the **Tasks** tab, click **Agent job**.
3. In the **Agent selection** section, for **Agent pool**, select **Azure Pipelines**.
4. For **Agent Specification**, select the same agent as you specified for the build agent earlier, in this example **ubuntu-22.04**.

   ![Azure DevOps release pipeline agent job definition](<../../_media/release_pipeline_agent_job_e28880_5afde3.png>)
5. Click **Save > OK**.

### Step 3.3: Set the Python version for the release agent

1. Click the plus sign in the **Agent job** section, indicated by the red arrow in the following figure. A searchable list of available tasks appears. There is also a **Marketplace** tab for third-party plug-ins that can be used to supplement the standard Azure DevOps tasks. You will add several tasks to the release agent during the next several steps.

   ![Azure DevOps add task](<../../_media/release_pipeline_add_task_47737e_45bfa7.png>)
2. The first task you add is **Use Python version**, located on the **Tool** tab. If you cannot find this task, use the **Search** box to look for it. When you find it, select it and then click the **Add** button next to the **Use Python version** task.

   ![Azure DevOps set python version 1](<../../_media/release_pipeline_set_python_version_a758_1b1fc1.png>)
3. As with the build pipeline, you want to make sure that the Python version is compatible with the scripts called in subsequent tasks. In this case, click the **Use Python 3.x** task next to **Agent job**, and then set **Version spec** to `3.10`. Also set **Display name** to `Use Python 3.10`. This pipeline assumes that you are using Databricks Runtime 13.3 LTS on the clusters, which have Python 3.10.12 installed.

   ![Azure DevOps set python version 2](<../../_media/use_python_version_c41806_62687b.png>)
4. Click **Save > OK**.

### Step 3.4: Unpackage the build artifact from the build pipeline

1. Next, have the release agent extract the Python wheel file, related release settings files, the notebooks, and the Python code file from the zip file by using the **Extract files** task: click the plus sign in the **Agent job** section, select the **Extract files** task on the **Utility** tab, and then click **Add**.
2. Click the **Extract files** task next to **Agent job**, set **Archive file patterns** to `**/*.zip`, and set the **Destination folder** to the system variable `$(Release.PrimaryArtifactSourceAlias)/Databricks`. Also set **Display name** to `Extract build pipeline artifact`.

   Note

   `$(Release.PrimaryArtifactSourceAlias)` represents an Azure DevOps-generated alias to identify the primary artifact source location on the release agent, for example `_<your-github-alias>.<your-github-repo-name>`. The release pipeline sets this value as the environment variable `RELEASE_PRIMARYARTIFACTSOURCEALIAS` in the **Initialize job** phase for the release agent. See [Classic release and artifacts variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/release/variables?view=azure-devops&tabs=batch).
3. Set **Display name** to `Extract build pipeline artifact`.

   ![Azure DevOps unpackage](<../../_media/unpackage_build_artifact_36314f_3b9d42.png>)
4. Click **Save > OK**.

### Step 3.5: Set the DATABRICKS\_BUNDLE\_ROOT environment variable

For this article's example to operate as expected, you must set an environment variable named `DATABRICKS_BUNDLE_ROOT` in the release pipeline. Declarative Automation Bundles uses this environment variable to determine where the `databricks.yml` file is located. To set this environment variable:

1. Use the **Environment Variables** task: click the plus sign again in the **Agent job** section, select the **Environment Variables** task on the **Utility** tab, and then click **Add**.

   Note

   If the **Environment Variables** task is not visible on the **Utility** tab, enter `Environment Variables` in the **Search** box and follow the on-screen instructions to add the task to the **Utility** tab. This might require you to leave Azure DevOps and then come back to this location where you left off.
2. For **Environment Variables (comma separated)**, enter the following definition: `DATABRICKS_BUNDLE_ROOT=$(Agent.ReleaseDirectory)/$(Release.PrimaryArtifactSourceAlias)/Databricks`.

   Note

   `$(Agent.ReleaseDirectory)` represents an Azure DevOps-generated alias to identify the release directory location on the release agent, for example `/home/vsts/work/r1/a`. The release pipeline sets this value as the environment variable `AGENT_RELEASEDIRECTORY` in the **Initialize job** phase for the release agent. See [Classic release and artifacts variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/release/variables?view=azure-devops&tabs=batch). For information about `$(Release.PrimaryArtifactSourceAlias)`, see the note in the preceding step.
3. Set **Display name** to `Set DATABRICKS_BUNDLE_ROOT environment variable`.

   ![Set DATABRICKS_BUNDLE_ROOT environment variable](<../../_media/set_bundle_root_env_var_f36594_9ee885.png>)
4. Click **Save > OK**.

### Step 3.6. Install the Databricks CLI and Python wheel build tools

1. Next, install the Databricks CLI and Python wheel build tools on the release agent. The release agent will call the Databricks CLI and Python wheel build tools in the next few tasks. To do this, use the **Bash** task: click the plus sign again in the **Agent job** section, select the **Bash** task on the **Utility** tab, and then click **Add**.
2. Click the **Bash Script** task next to **Agent job**.
3. For **Type**, select **Inline**.
4. Replace the contents of **Script** with the following command, which installs the Databricks CLI and Python wheel build tools:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sh
   pip install wheel
   ```
5. Set **Display name** to `Install Databricks CLI and Python wheel build tools`.

   ![Azure DevOps release pipeline install packages](<../../_media/release_pipeline_install_packages_ac58d5_2f312b.png>)
6. Click **Save > OK**.

### Step 3.7: Validate the Databricks Asset Bundle

In this step, you make sure that the `databricks.yml` file is syntactically correct.

1. Use the **Bash** task: click the plus sign again in the **Agent job** section, select the **Bash** task on the **Utility** tab, and then click **Add**.
2. Click the **Bash Script** task next to **Agent job**.
3. For **Type**, select **Inline**.
4. Replace the contents of **Script** with the following command, which uses the Databricks CLI to check whether the `databricks.yml` file is syntactically correct:

   ```bash
   databricks bundle validate -t $(BUNDLE_TARGET)
   ```
5. Set **Display name** to `Validate bundle`.
6. Click **Save > OK**.

### Step 3.8: Deploy the bundle

In this step, you build the Python wheel file and deploy the built Python wheel file, the two Python notebooks, and the Python file from the release pipeline to your Azure Databricks workspace.

1. Use the **Bash** task: click the plus sign again in the **Agent job** section, select the **Bash** task on the **Utility** tab, and then click **Add**.
2. Click the **Bash Script** task next to **Agent job**.
3. For **Type**, select **Inline**.
4. Replace the contents of **Script** with the following command, which uses the Databricks CLI to build the Python wheel file and to deploy this article's example files from the release pipeline to your Azure Databricks workspace:

   ```bash
   databricks bundle deploy -t $(BUNDLE_TARGET)
   ```
5. Set **Display name** to `Deploy bundle`.
6. Click **Save > OK**.

### Step 3.9: Run the unit test notebook for the Python wheel

In this step, you run a job that runs the unit test notebook in your Azure Databricks workspace. This notebook runs unit tests against the Python wheel library's logic.

1. Use the **Bash** task: click the plus sign again in the **Agent job** section, select the **Bash** task on the **Utility** tab, and then click **Add**.
2. Click the **Bash Script** task next to **Agent job**.
3. For **Type**, select **Inline**.
4. Replace the contents of **Script** with the following command, which uses the Databricks CLI to run the job in your Azure Databricks workspace:

   ```bash
   databricks bundle run -t $(BUNDLE_TARGET) run-unit-tests
   ```
5. Set **Display name** to `Run unit tests`.
6. Click **Save > OK**.

### Step 3.10: Run the notebook that calls the Python wheel

In this step, you run a job that runs another notebook in your Azure Databricks workspace. This notebook calls the Python wheel library.

1. Use the **Bash** task: click the plus sign again in the **Agent job** section, select the **Bash** task on the **Utility** tab, and then click **Add**.
2. Click the **Bash Script** task next to **Agent job**.
3. For **Type**, select **Inline**.
4. Replace the contents of **Script** with the following command, which uses the Databricks CLI to run the job in your Azure Databricks workspace:

   ```bash
   databricks bundle run -t $(BUNDLE_TARGET) run-dabdemo-notebook
   ```
5. Set **Display name** to `Run notebook`.
6. Click **Save > OK**.

You have now completed configuring your release pipeline. It should look as follows:

![Azure DevOps finished release pipeline configuration](<../../_media/azure_devops_release_pipeline_3faab1_85fdbe.png>)
