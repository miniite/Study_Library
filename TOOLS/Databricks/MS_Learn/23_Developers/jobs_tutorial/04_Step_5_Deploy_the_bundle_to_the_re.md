---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jobs_tutorial/04_Step_5_Deploy_the_bundle_to_the_re"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop a job with Declarative Automation Bundles - Step 5: Deploy the bundle to the remote workspace

[← Step 3: Explore the bundle](<03_Step_3_Explore_the_bundle.md>) · [Step 6: Run the deployed job →](<05_Step_6_Run_the_deployed_job.md>) · section 4/5 of [Develop a job with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with jobs in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Next, deploy the job to your remote Azure Databricks workspace and verify the job within your workspace.

1. From the bundle root, use the Databricks CLI to run the `bundle deploy` command:

   ```bash
   databricks bundle deploy --target dev
   ```
2. Confirm that the notebook was deployed:

   1. In your Azure Databricks workspace's sidebar, click **Workspace**.
   2. Click into the **Users > `<your-username>` > .bundle > `<project-name>` > dev > files > src** folder. The notebook should be in this folder.
3. Check whether the job was created:

   1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
   2. Optionally, select the **Jobs** and **Owned by me** filters.
   3. Click **[dev `<your-username>`] `sample_job`**.
   4. Click the **Tasks** tab. There should be one **notebook\_task**.

If you make any changes to your bundle after this step, you should repeat steps 4-5 to check whether your bundle configuration is still valid and then redeploy the project.
