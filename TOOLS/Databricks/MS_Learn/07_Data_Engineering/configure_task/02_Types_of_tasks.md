---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_task/02_Types_of_tasks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit tasks in Lakeflow Jobs - Types of tasks

[← Create or configure a task](<01_Create_or_configure_a_task.md>) · [Disable a task →](<03_Disable_a_task.md>) · section 2/4 of [Configure and edit tasks in Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Create, configure, and edit tasks in a Lakeflow Job in the workspace UI, including task types, retries, and run-duration thresholds.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configuration options and instructions vary by task. The following task types are available:

- ![Notebook icon.](<../../_media/notebookicon_17a6eb_3395a3.svg>) [Notebook](<../notebook.md>)
- ![Lakeflow designer icon.](<../../_media/lakeflowdesignericon_6ee725_49198f.svg>) [Visual data prep](<../notebook.md#visual-data-prep>)
- ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) [Lakeflow Integrations](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/lakeflow-integrations) (Beta)

- ![Lock share icon.](<../../_media/lockshareicon_6b51b7_b73d69.svg>) [Clean Room notebook](<../clean_room_notebook.md>)

- ![Python icon.](<../../_media/pythonicon_21dd41_14f3f0.svg>) [Python script](<../python_script.md>)
- ![Python icon.](<../../_media/pythonicon_21dd41_14f3f0.svg>) [Python wheel](<../python_wheel.md>)
- ![SQL icon.](<../../_media/sqlicon_ba986f_51b715.svg>) [SQL](<../sql.md>)
- ![Pipeline icon.](<../../_media/pipelineicon_2221aa_c2cb8b.svg>) [Pipeline](<../pipeline/_index.md>)
- ![Sync icon.](<../../_media/syncicon_99878b_3ae419.svg>) [Database Table Sync pipeline](<../pipeline/_index.md>)
- ![Ingestion icon.](<../../_media/ingestionicon_e76b5a_6a9ca2.svg>) [Ingestion pipeline](<../pipeline/02_Run_a_pipeline_continuously_with_a.md#ingestion-pipeline>)
- ![Notification icon.](<../../_media/notificationicon_ca98a4_da821d.svg>) [SQL Alert](<../alert.md>) (Public Preview)
- ![Dashboard icon.](<../../_media/dashboardicon_57dc7a_544caa.svg>) [Dashboards](<../dashboard.md>)
- ![Power bi icon.](<../../_media/powerbiicon_cff9d3_adc58c.svg>) [Power BI](<../powerbi/_index.md>)
- ![Dbt icon.](<../../_media/dbticon_85f1d1_8092bd.svg>) [dbt](<../dbt.md>)
- ![Dbt icon.](<../../_media/dbticon_85f1d1_8092bd.svg>) [dbt platform](<../dbt_platform.md>) (Public Preview)
- ![File icon.](<../../_media/fileicon_8fb846_e5b8bd.svg>) [JAR](<../jar.md>)
- ![Spark icon.](<../../_media/sparkicon_6ded91_e81906.svg>) [Spark Submit](<../spark_submit/_index.md>)
- ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) [Run Job](<../run_job.md>)
- ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) [Genie Code](<../genie_code.md>) (Beta)
- ![If else icon.](<../../_media/ifelseicon_e5ae17_eaaf29.svg>) [If/else](<../if_else.md>)
- ![Loop icon.](<../../_media/loopicon_358c01_c30e7a.svg>) [For each](<../for_each.md>)

## Clone a task

Clone tasks to copy all the configurations of an existing task, including upstream dependencies.

To clone a task, do the following:

1. Select the task in the task graph.
2. Click ![Clone task button](<../../_media/clone_icon_0539c5_43dda1.png>).
3. Specify a **Cloned task name** and click **Clone**.
