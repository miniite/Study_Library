---
id: "TOOLS/Databricks/MS_Learn/23_Developers/workspace_author/02_Add_new_files_to_a_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author bundles in the workspace - Add new files to a bundle

[← Create a bundle](<01_Create_a_bundle.md>) · [Add an existing resource to a bundle →](<03_Add_an_existing_resource_to_a_bund.md>) · section 2/4 of [Author bundles in the workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to author Declarative Automation Bundles in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A bundle contains the `databricks.yml` file that defines deployment and workspace configurations, source files, such as notebooks, Python files, and test files, and definitions and settings for Databricks resources, such as Lakeflow Jobs and Lakeflow pipelines. Similar to any workspace folder, you can add new files to your bundle.

Tip

To open a new tab to the bundle view that lets you modify bundle files, navigate to the bundle folder in the workspace, then click **Open in editor** to the right of the bundle name.

### Add source code files

To add new notebooks or other files to a bundle in the workspace UI, navigate to the bundle folder, then:

- Click **Create** in the upper right and choose one of the following file types to add to your bundle: Notebook, File, Query, Dashboard.
- Alternatively, click the kebab to the left of **Share** and import a file.

Note

In order for the file to be part of the bundle deployment, after you add a file to your bundle folder you must add it to the `databricks.yml` bundle configuration, or create a job or pipeline definition file that includes it. See [Add an existing resource to a bundle](#add-existing).

### Create a resource definition

Bundles contain definitions for resources such as jobs and pipelines to include in a deployment. When the bundle is deployed, resources defined in the bundle are created in the workspace (or updated if they have already been deployed). These definitions are specified in YAML or Python, and you can create and edit these configurations directly in the UI.

1. Navigate to the bundle folder in the workspace where you want to define a new resource.

   Tip

   If you have previously opened the bundle in the editor in the workspace, it appears as a space. See [Spaces](<../../05_Workspace_UI/workspace_browser.md#context>).
2. To the right of the bundle name, click **Open in editor** to navigate to the bundle editor view.
3. Click the deployment icon for the bundle to switch to the **Deployments** panel.

   ![Deployments panel icon](<../../_media/deployment_icon_fb974c_cf6941.png>)
4. In the **Bundle resources** section, click **Add**, then choose a resource definition to create.

#### New job definition

To create a bundle configuration file that defines a job:

1. In the **Bundle resources** section of the **Deployments** panel, click **Add**, then **New job definition**.

   ![Create job definition](<../../_media/job_definition_060750_32df22.png>)
2. Type a name for the job into the **Job name** field of the **Create job definition** dialog. Click **Create**.
3. Add YAML to the job definition file that was created. The following example YAML defines a job that runs a notebook:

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

For details about defining a job in YAML, see [job](<../resources/_index.md>). For YAML syntax for other supported job task types, see [Add tasks to jobs in Declarative Automation Bundles](<../job_task_types.md>).

#### New pipeline definition

Note

If you have enabled the [Lakeflow Pipelines Editor](<../../07_Data_Engineering/multi_file_editor/_index.md>) in your workspace, see [New ETL pipeline](#etl).

To add a pipeline definition to your bundle:

1. In the **Bundle resources** section of the **Deployments** panel, click **Add**, then **New pipeline definition**.
2. Type a name for the pipeline into the **Pipeline name** field of the **Add pipeline to existing bundle** dialog.
3. Click **Add and deploy**.

For a pipeline with the name `test_pipeline` that runs a notebook, the following YAML is created in a file `test_pipeline.pipeline.yml`:

```yaml
resources:
  pipelines:
    test_pipeline:
      name: test_pipeline
      libraries:
        - notebook:
            path: ../test_pipeline.ipynb
      serverless: true
      catalog: main
      target: test_pipeline_${bundle.environment}
```

You can modify the configuration to run an existing notebook. For details about defining a pipeline in YAML, see [pipeline](<../resources/_index.md>).

#### New ETL pipeline

To add a new ETL pipeline definition:

1. In the **Bundle resources** section of the **Deployments** panel, click **Add**, then **New ETL pipeline**.
2. Type a name for the pipeline into the **Name** field of the **Add pipeline to existing bundle** dialog. The name must be unique within the workspace.
3. For the **Use personal schema** field, select **Yes** for development scenarios and **No** for production scenarios.
4. Select a **Default catalog** and a **Default schema** for the pipeline.
5. Choose a language for the pipeline source code.
6. Click **Add and deploy**.

   ![Create an ETL pipeline dialog](<../../_media/create_pipeline_911fc2_5909dd.png>)
7. Review the details in the **Deploy to dev** confirmation dialog, then click **Deploy**.

An ETL pipeline is created with example exploration and transformation tables.

![ETL pipeline in a bundle in the workspace](<../../_media/etl_pipeline_952b7f_90dce9.png>)

For a pipeline with the name `rad_pipeline`, the following YAML is created in a file `rad_pipeline.pipeline.yml`. This pipeline is configured to run on serverless compute. For pipeline configuration reference, see [pipeline](<../resources/_index.md>).

```yaml
resources:
  pipelines:
    rad_pipeline:
      name: rad_pipeline
      libraries:
        - glob:
            include: transformations/**
      serverless: true
      catalog: main
      schema: ${workspace.current_user.short_name}
      root_path: .
```

#### New dashboard definition

To create a bundle configuration file that defines a dashboard:

1. In the **Bundle resources** section of the **Deployments** panel, click **Add**, then **New dashboard definition**.
2. Type a name for the dashboard into the **Dashboard name** field of the **Add dashboard to existing bundle** dialog.
3. Select a **Warehouse** for the dashboard. Click **Add and deploy**.

A new empty dashboard and a configuration `*.dashboard.yml` file are created in the bundle. The dashboard is stored in the warehouse specified in the configuration file.

For details about dashboards, see [Dashboards](<../../16_Business_intelligence/dashboards.md>). For YAML syntax for dashboard configuration, see [dashboard](<../resources/_index.md>).
