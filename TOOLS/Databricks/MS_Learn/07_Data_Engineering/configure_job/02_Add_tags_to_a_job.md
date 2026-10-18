---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_job/02_Add_tags_to_a_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit Lakeflow Jobs - Add tags to a job

[← Minimum configuration for a job + Create a new job](<01_Minimum_configuration_for_a_job_Cr.md>) · [Rename, clone, or delete a job →](<03_Rename_clone_or_delete_a_job.md>) · section 2/5 of [Configure and edit Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Create, configure, and edit Lakeflow Jobs in the workspace UI: set schedules and triggers, control flow, parameters, tags, compute, and concurrency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add labels or key-value attributes to your job, you can add *tags* when you edit the job. You can use tags to filter jobs in the [Jobs list](<../monitor/_index.md>). For example, you can use a `department` tag to filter all jobs that belong to a specific department.

Note

Because job tags are not designed to store sensitive information such as personally identifiable information or passwords, Databricks recommends using tags for non-sensitive values only.

Tags also propagate to job clusters created when a job is run, allowing you to use tags with your existing [cluster monitoring](<../../25_Administration/usage_detail_tags.md>).

Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Tag** in the **Job details** side pane to add or edit tags. You can add the tag as a label or key-value pair. To add a label, enter the label in the **Key** field and leave the **Value** field empty.

## Use Git with jobs

You can configure job tasks to check out source code directly from a remote Git repository. For instructions and best practices, including sparse checkout for large repositories, see [Use Git with Lakeflow Jobs](<../git/_index.md>).

## Add a serverless usage policy to a job

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

If your workspace uses serverless usage policies to attribute serverless usage, you can select your job's serverless usage policy using the **Usage policy** setting in the **Job details** side pane. See [Attribute usage with serverless usage policies](<../../25_Administration/budget_policies.md>).
