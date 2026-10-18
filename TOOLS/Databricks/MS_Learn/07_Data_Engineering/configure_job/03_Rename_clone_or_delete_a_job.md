---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_job/03_Rename_clone_or_delete_a_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit Lakeflow Jobs - Rename, clone, or delete a job

[← Add tags to a job](<02_Add_tags_to_a_job.md>) · [Configure thresholds for job run duration or streaming backlog metrics →](<04_Configure_thresholds_for_job_run_d.md>) · section 3/5 of [Configure and edit Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Create, configure, and edit Lakeflow Jobs in the workspace UI: set schedules and triggers, control flow, parameters, tags, compute, and concurrency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To rename a job, go to the Jobs UI, click the job name, and enter a new name.

You can quickly create a new job by cloning an existing job. Cloning a job creates an identical copy of the job except for the job ID. To clone a job, do the following:

1. Click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) Jobs & Pipelines on the left sidebar.
2. Click the name of the job you want to clone to open the Jobs UI.
3. Click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) next to the **Run now** button.
4. Select **Clone job** from the drop-down menu.
5. Enter a name for the cloned job.
6. Click **Clone**.

### Delete a job

To delete a job, go to the job page, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) next to the job name, and select **Delete job** from the drop-down menu.
