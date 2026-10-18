---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor/06_View_and_run_a_job_created_with_De"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Lakeflow Jobs - View and run a job created with Declarative Automation Bundles

[← How Azure Databricks determines job run status](<05_How_Azure_Databricks_determines_jo.md>) · [Export job run results →](<07_Export_job_run_results.md>) · section 6/7 of [Monitor Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Monitor Lakeflow Jobs in the Azure Databricks UI: view jobs and runs, inspect run details and run status, view task run history, and export run results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor](https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the Lakeflow Jobs UI to view and run jobs deployed by [Declarative Automation Bundles](<../../23_Developers/jobs_tutorial/_index.md>). By default, these jobs are read-only in the Jobs UI. To edit a job deployed by a bundle, change the bundle configuration file and redeploy the job. Applying changes only to the bundle configuration ensures that the bundle source files always capture the current job configuration.

However, if you must make immediate changes to a job, you can disconnect the job from the bundle configuration to enable editing the job settings in the UI. To disconnect the job, click **Disconnect from source**. In the **Disconnect from source** dialog, click **Disconnect** to confirm.

Any changes you make to the job in the UI are not applied to the bundle configuration. To apply changes you make in the UI to the bundle, you must manually update the bundle configuration. To reconnect the job to the bundle configuration, redeploy the job using the bundle.
