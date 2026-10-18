---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pipelines_tutorial/04_Step_5_Deploy_the_pipeline_to_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipelines with Declarative Automation Bundles - Step 5: Deploy the pipeline to the remote workspace

[← Step 3: Explore the bundle](<03_Step_3_Explore_the_bundle.md>) · [Step 6: Run the deployed pipeline →](<05_Step_6_Run_the_deployed_pipeline.md>) · section 4/5 of [Develop pipelines with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Next, deploy the bundle to your remote Azure Databricks workspace and verify the pipeline in your workspace.

1. From the bundle root, use a Databricks CLI `deploy` command:

   ```bash
   databricks bundle deploy --target dev
   ```

   Or:

   ```bash
   databricks pipelines deploy --target dev
   ```

   Note

   The default template includes a job that runs the pipeline every day, but this is paused for the target `dev` deployment mode. See [Declarative Automation Bundles deployment modes](<../deployment_modes.md>).
2. Confirm that the bundle was deployed:

   1. In your Azure Databricks workspace's sidebar, click **Workspace**.
   2. Click into the **Users > `<your-username>` > `.bundle`** folder and find your bundle project.
3. Check whether your pipeline was created:

   1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
   2. Optionally, select the **Pipelines** and **Owned by me** filters.
   3. Click **[dev `<your-username>`] `<project-name>`\_etl**.

If you make any changes to your bundle after this step, you should repeat steps 4-5 to check whether your bundle configuration is still valid and then redeploy the project.
