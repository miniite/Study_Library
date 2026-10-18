---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/data_pipeline_get_started/05_Step_4_Create_a_job_to_run_the_pip"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline with Lakeflow pipelines - Step 4: Create a job to run the pipeline

[← Step 3: Explore the datasets created by your pipeline](<04_Step_3_Explore_the_datasets_create.md>) · [overview ↑](<_index.md>) · section 5/5 of [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to create and deploy an ETL (extract, transform, and load) pipeline with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started](https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Next, create a workflow to automate data ingestion, processing, and analysis steps using a Databricks job that runs on a schedule.

1. At the top of the editor, choose the **Schedule** button.
2. If the **Schedules** dialog appears, choose **Add schedule**.
3. This opens the **New schedule** dialog, where you can create a job to run your pipeline on a schedule.
4. Optionally, give the job a name.
5. By default, the schedule is set to run once per day. You can accept this defaut, or set your own schedule. Choosing **Advanced** gives you the option to set a specific time that the job will run. Selecting **More options** allows you to create notifications when the job runs.
6. Select **Create** to apply the changes and create the job.

Now the job will run daily to keep your pipeline up to date. You can choose **Schedule** again to view the list of schedules. You can manage schedules for your pipeline from that dialog, including adding, editing, or removing schedules.

Clicking the name of the schedule (or job) takes you to the job's page in the **Jobs & pipelines** list. From there you can view details about job runs, including the history of runs, or run the job immediately with the **Run now** button.

See [Monitor Lakeflow Jobs](<../../07_Data_Engineering/monitor/_index.md>) for more information about job runs.

## Additional resources

- To learn more about data processing pipelines, see [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>)
- To learn more about Databricks Notebooks, see [Databricks notebooks](<../../20_Notebooks/notebooks.md>).
- To learn more about Lakeflow Jobs, see [What are jobs?](<../../07_Data_Engineering/jobs.md#jobs>)
- To learn more about Delta Lake, see [What is Delta Lake in Azure Databricks?](<../../21_Tables/delta/_index.md>)
