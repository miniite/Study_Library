---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor/01_View_jobs_and_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Lakeflow Jobs - View jobs and pipelines

[← overview](<_index.md>) · [View recent runs across all jobs and pipelines →](<02_View_recent_runs_across_all_jobs_a.md>) · section 1/7 of [Monitor Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Monitor Lakeflow Jobs in the Azure Databricks UI: view jobs and runs, inspect run details and run status, view task run history, and export run results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor](https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view the list of jobs you have access to, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar. The **Jobs & pipelines** tab in the Lakeflow Jobs UI lists information about all available jobs and pipelines, such as the creator, the trigger (if any), and the result of the last five runs.

To change the columns displayed in the list, click ![Column settings icon](<../../_media/columnsicon_bf1b2b_3a5af5.svg>) and select or deselect columns.

Important

The unified **Jobs & pipelines** list is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). You can disable the feature and return to the default experience by disabling **Jobs and pipelines: Unified management, search, & filtering**. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>) for more information.

You can filter jobs in the **Jobs & pipelines** list as shown in the following screenshot.

![Jobs list view with callouts.](<../../_media/jobs_list_screenshot_df3894_f77313.png>)

1. **Text search**: keyword search is supported for the **Name** and **Job ID** fields. To search for a tag created with a key and value, you can search by the key, the value, or both the key and value. For example, for a tag with the key `department` and the value `finance`, you can search for `department` or `finance` to find matching jobs. To search by the key and value, enter the key and value separated by a colon (for example, `department:finance`).
2. **Type**: select only jobs, pipelines, or all.
3. **Owner**: select only the jobs or pipelines you own.
4. **Favorites**: select all jobs or pipelines you have marked as favorites.
5. **Tags**: Use [tags](<../configure_job/_index.md>). To search by tag you can use the tags drop-down menu to filter for up to five tags at the same time or directly use the keyword search.
6. **Run as**: Filter by up to two `run as` values.

To start a job or pipeline, click the ![Play Icon](<../../_media/playicon_38fb6a_76d05f.svg>) play button. To stop a workflow, click the ![Stop Icon](<../../_media/stopicon_12bb55_575b45.svg>) stop button. To access other actions, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>). For example, you can delete the workflow or access settings for a pipeline from this menu.
