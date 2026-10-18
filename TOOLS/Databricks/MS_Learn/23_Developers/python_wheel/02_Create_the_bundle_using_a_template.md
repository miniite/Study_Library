---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_wheel/02_Create_the_bundle_using_a_template"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python-wheel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a Python wheel file using Declarative Automation Bundles - Create the bundle using a template

[← Requirements](<01_Requirements.md>) · [Build the whl using Poetry or setuptools →](<03_Build_the_whl_using_Poetry_or_setu.md>) · section 2/3 of [Build a Python wheel file using Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to build and deploy Python wheel files in Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python-wheel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python-wheel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create the bundle using the Declarative Automation Bundles [default bundle template for Python](<../templates/_index.md>). This bundle consists of files to build into a Python wheel file and the definition of an Azure Databricks job to build this Python wheel file. You then validate, deploy, and build the deployed files into a Python wheel file from the Python wheel job within your Azure Databricks workspace.

If you want to create a bundle from scratch, see [Create a bundle manually](<../manual_bundle/_index.md>).

### Step 1: Create the bundle

A bundle contains the assets you want to deploy and the settings for the workflows you want to run.

1. Use your terminal or command prompt to switch to a directory on your local development machine that will contain the template's generated bundle.
2. Use the Databricks CLI version to run the `bundle init` command:

   ```bash
   databricks bundle init
   ```
3. For `Template to use`, leave the default value of `default-python` by pressing `Enter`.
4. For `Unique name for this project`, leave the default value of `my_project`, or type a different value, and then press `Enter`. This determines the name of the root directory for this bundle. This root directory is created within your current working directory.
5. For `Include a job that runs a notebook`, select `no` and press `Enter`. This instructs the Databricks CLI to not add a sample notebook to your bundle.
6. For `Include an ETL pipeline`, select `no` and press `Enter`. This instructs the Databricks CLI to not define a sample pipeline in your bundle.
7. For `Include a stub (sample) Python package`, leave the default value of `yes` by pressing `Enter`. This instructs the Databricks CLI to add sample Python wheel package files and related build instructions to your bundle.
8. For `Use serverless`, select `yes` and press `Enter`. This instructs the Databricks CLI to configure your bundle to run on serverless compute.
9. For `Default catalog for any tables created by this project [hive_metastore]`, enter the name of an existing Unity Catalog catalog.
10. For `Use a personal schema for each user working on this project.`, select `yes`.

### Step 2: Explore the bundle

To view the files that the template generated, switch to the root directory of your newly created bundle and open this directory with your preferred IDE. Files of particular interest include the following:

- `databricks.yml`: This file specifies the bundle's name, includes references to the bundle's files, specifies `whl` build settings, defines catalog and schema variables, and specifies settings for target workspaces.
- `resources/sample_job.job.yml`: This file specifies the Python wheel job's settings. For information about job settings, see [job](<../resources/_index.md>).
- `src/`: This folder includes the files that the Python wheel job uses to build the Python wheel file.
- `tests/`: This folder contains sample unit tests.
- `README.md`: This file contains additional information about getting started and using this bundle template.

Note

If you want to install the Python wheel file on a cluster with Databricks Runtime 12.2 LTS or below, you must add the following top-level mapping to the `databricks.yml` file:

```yaml
# Applies to all tasks of type python_wheel_task.
experimental:
  python_wheel_wrapper: true
```

### Step 3: Validate the bundle configuration

Now check whether the bundle configuration is valid.

1. From the root directory, use the Databricks CLI to run the `bundle validate` command:

   ```bash
   databricks bundle validate
   ```
2. If a summary of the bundle configuration is returned, then the validation succeeded. If any errors are returned, fix the errors, and then repeat this step.

### Step 4: Deploy the bundle to the remote workspace

Next, deploy the bundle to your remote Azure Databricks workspace. This builds the Python wheel file. Verify a Azure Databricks job is created within your workspace.

1. From the bundle root, use the Databricks CLI to run the `bundle deploy` command:

   ```bash
   databricks bundle deploy --target dev
   ```
2. Confirm that the locally built Python wheel file was deployed:

   1. In your Azure Databricks workspace's sidebar, click **Workspace**.
   2. Click into the following folder: **Workspace > Users > `<your-username>` > .bundle > `<project-name>` > dev > artifacts > .internal > `<whl-file-name>.whl`**.

   The Python wheel file should be in this folder.
3. Check whether the job was created:

   1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
   2. Optionally, select the **Jobs** and **Owned by me** filters.
   3. Click **[dev `<your-username>`] `sample_job`**.
   4. Click the **Tasks** tab. There should be one **python\_wheel\_task**.

If you make any changes to your bundle after this step, repeat steps 3-4 to check whether your bundle configuration is still valid and then redeploy the project.

### Step 5: Run the deployed project

Now trigger a run of the Azure Databricks job in your workspace.

1. From the root directory, use the Databricks CLI to run the `bundle run` command:

   ```bash
   databricks bundle run --target dev sample_job
   ```
2. Copy the value of `Run URL` that appears in your terminal and paste this value into your web browser to open your Azure Databricks workspace.
3. In your Azure Databricks workspace, after the task completes successfully and shows a green title bar, click the job task to see the results.
