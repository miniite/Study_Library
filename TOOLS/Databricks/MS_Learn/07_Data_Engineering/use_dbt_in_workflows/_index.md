---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_dbt_in_workflows"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dbt transformations in Lakeflow Jobs

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows)

<!-- explainer:start -->
> **From Microsoft Learn** - Run dbt Core transformations as a task in a Lakeflow Job to automate, schedule, monitor, and archive your dbt project alongside other workflow tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can run your dbt Core projects as a task in a job. By running your dbt Core project as a job task, you can benefit from the following Lakeflow Jobs features:

- Automate your dbt tasks and schedule workflows that include dbt tasks.
- Monitor your dbt transformations and send notifications on the status of the transformations.
- Include your dbt project in a workflow with other tasks. For example, your workflow can ingest data with Auto Loader, transform the data with dbt, and analyze the data with a notebook task.
- Automatic archiving of the artifacts from job runs, including logs, results, manifests, and configuration.

To learn more about dbt Core, see the [dbt documentation](https://docs.getdbt.com/docs/introduction).

## Sections (read in order)

1. [Development and production workflow](<01_Development_and_production_workflo.md>)
2. [Create and run your first dbt job](<02_Create_and_run_your_first_dbt_job.md>)
3. [API example](<03_API_example.md>)
4. [Access dbt task output and artifacts](<04_Access_dbt_task_output_and_artifac.md>)
5. [(Advanced) Run dbt with a custom profile](<05_Advanced_Run_dbt_with_a_custom_pro.md>)
6. [(Advanced) Use dbt Python models in a workflow](<06_Advanced_Use_dbt_Python_models_in.md>)
