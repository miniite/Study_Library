---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/10_Step_8_Create_a_job_to_run_the_ETL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Step 8: Create a job to run the ETL pipeline

[← Step 7: Create a materialized view that tracks who has changed their information the most](<09_Step_7_Create_a_materialized_view.md>) · [overview ↑](<_index.md>) · section 10/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Next, create a workflow to automate the data ingestion, processing, and analysis steps in your pipeline using a Databricks job.

1. At the top of the editor, choose the **Schedule** button.
2. If the **Schedules** dialog appears, choose **Add schedule**.
3. This opens the **New schedule** dialog, where you can create a job to run your pipeline on a schedule.
4. Optionally, give the job a name.
5. By default, the schedule is set to run once per day. You can accept this default, or set your own schedule. Choosing **Advanced** gives you the option to set a specific time that the job will run. Selecting **More options** allows you to create notifications when the job runs.
6. Select **Create** to apply the changes and create the job.

Now the job will run daily to keep your pipeline up to date. You can choose **Schedule** again to view the list of schedules. You can manage schedules for your pipeline from that dialog, including adding, editing, or removing schedules.

Clicking the name of the schedule (or job) takes you to the job's page in the **Jobs & pipelines** list. From there you can view details about job runs, including the history of runs, or run the job immediately with the **Run now** button.

See [Monitor Lakeflow Jobs](<../monitor/_index.md>) for more information about job runs.

## Additional resources

- [Spark Declarative Pipelines on Lakeflow](<../ldp.md>)
- [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<../../04_Get_started_tutorials/data_pipeline_get_started/_index.md>)
- [Change data capture and snapshots](<../what_is_cdc/_index.md>)
- [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>)
- [Convert a pipeline into a bundle project](<../convert_to_dab/_index.md>)
- [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/)
