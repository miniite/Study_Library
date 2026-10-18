---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jobs_tutorial/05_Step_6_Run_the_deployed_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop a job with Declarative Automation Bundles - Step 6: Run the deployed job

[← Step 5: Deploy the bundle to the remote workspace](<04_Step_5_Deploy_the_bundle_to_the_re.md>) · [overview ↑](<_index.md>) · section 5/5 of [Develop a job with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with jobs in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now trigger a run of the job in your workspace from the command line.

1. From the root directory, use the Databricks CLI to run the `bundle run` command:

   ```bash
   databricks bundle run --target dev sample_job
   ```
2. Copy the value of `Run URL` that appears in your terminal and paste this value into your web browser to open your Azure Databricks workspace. See [View and run a job created with Declarative Automation Bundles](<../../07_Data_Engineering/monitor/_index.md>)
3. In your Azure Databricks workspace, after the job task completes successfully and shows a green title bar, click the job task to see the results.

If you make any changes to your bundle after this step, you should repeat steps 4-6 to check whether your bundle configuration is still valid, redeploy the project, and run the redeployed project.

## Step 7: Run tests

Finally, use `pytest` to run tests locally:

```
uv run pytest
```

## Step 8: Clean up

In this step, you delete the deployed notebook and the job from your workspace.

1. From the root directory, use the Databricks CLI to run the `bundle destroy` command:

   ```bash
   databricks bundle destroy --target dev
   ```
2. When prompted to permanently all workspace files and directories, type `y` and press `Enter`.
3. If you also want to delete the bundle from your development machine, you can now delete the local project directory.
