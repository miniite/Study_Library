---
id: "TOOLS/Databricks/MS_Learn/23_Developers/manual_bundle/05_Step_6_Deploy_the_local_project_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a bundle manually - Step 6: Deploy the local project to the remote workspace

[← Step 4: Add a bundle configuration file to the project](<04_Step_4_Add_a_bundle_configuration.md>) · [Step 8: Clean up →](<06_Step_8_Clean_up.md>) · section 5/6 of [Create a bundle manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Create a bundle from scratch.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you deploy the two local notebooks to your remote Azure Databricks workspace and create the Azure Databricks job in your workspace.

1. Use the Databricks CLI to run the `bundle deploy` command as follows:

   ```bash
   databricks bundle deploy -t development
   ```
2. Check whether the two local notebooks were deployed: In your Azure Databricks workspace's sidebar, click **Workspace**.
3. Click into the **Users > `<your-username>` > .bundle > baby-names > development > files** folder. The two notebooks should be in this folder.
4. Check whether the job was created: In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
5. Optionally, select the **Jobs** and **Owned by me** filters.
6. Click **retrieve-filter-baby-names-job**.
7. Click the **Tasks** tab. There should be two tasks: **retrieve-baby-names-task** and **filter-baby-names-task**.

If you make any changes to your bundle after this step, you should repeat steps 6-7 to check whether your bundle configuration is still valid and then redeploy the project.

## Step 7: Run the deployed project

In this step, you run the Azure Databricks job in your workspace.

1. Use the Databricks CLI to run the `bundle run` command, as follows:

   ```bash
   databricks bundle run -t development retrieve-filter-baby-names-job
   ```
2. Copy the value of `Run URL` that appears in your terminal and paste this value into your web browser to open your Azure Databricks workspace.
3. In your Azure Databricks workspace, after the two tasks complete successfully and show green title bars, click the **filter-baby-names-task** task to see the query results.

If you make any changes to your bundle after this step, you should repeat steps 6-8 to check whether your bundle configuration is still valid, redeploy the project, and run the redeployed project.
