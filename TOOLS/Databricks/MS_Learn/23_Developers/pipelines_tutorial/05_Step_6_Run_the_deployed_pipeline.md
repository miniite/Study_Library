---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pipelines_tutorial/05_Step_6_Run_the_deployed_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipelines with Declarative Automation Bundles - Step 6: Run the deployed pipeline

[← Step 5: Deploy the pipeline to the remote workspace](<04_Step_5_Deploy_the_pipeline_to_the.md>) · [overview ↑](<_index.md>) · section 5/5 of [Develop pipelines with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now trigger a run of the pipeline in your workspace from the command line.

1. From the root directory, use the Databricks CLI `pipelines run` command. If there is only one pipeline in the project, you do not need to specify a pipeline name.

   ```bash
   databricks pipelines run my_pipeline_project_etl --target dev
   ```
2. Copy the value of `Update URL` that appears in your terminal and paste this value into your web browser to open your Azure Databricks workspace.
3. In your Azure Databricks workspace, after the pipeline run completes successfully, click the materialized views to see the details of each view.

If you make any changes to your bundle after this step, you should repeat steps 4-6 to check whether your bundle configuration is still valid, redeploy the project, and run the redeployed project.

## Step 7: Output history and event logs

The information provided by the `pipelines history` and `pipelines logs` commands can help diagnose failures.

To retrieve past runs for the pipeline:

```bash
databricks pipelines history my_pipeline_project_etl
```

```Output
Updates Summary for pipeline my_pipeline_project_etl:
Update ID: a62293ec-8a63-43b7-8629-b218d56dac7c
   State: COMPLETED
   Cause: API_CALL
   Creation Time: 2026-01-29T23:16:14Z
   Full Refresh: false
   Validate Only: false
```

To output (in JSON) the events of the pipeline's most recent update:

```bash
databricks pipelines logs my_pipeline_project_etl
```

Use `jq` to filter the results. See [Filter JSON output with `jq`](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/usage#jq).

## Step 8: Clean up

In this step, you delete the deployed bundle and the pipeline from your workspace.

1. From the root directory, use the Databricks CLI to run the `pipelines destroy` command:

   ```bash
   databricks pipelines destroy --target dev
   ```
2. When prompted to permanently destroy resources, the pipeline, and tables and views managed by the pipeline, type `y` and press `Enter`.
3. If you also want to delete the bundle from your development machine, you can now delete the local project directory.
