---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/file_arrival_triggers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when new files arrive

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers)

<!-- explainer:start -->
> **From Microsoft Learn** - Trigger a Lakeflow Job run when new files arrive in a Unity Catalog external location or volume, useful when data arrives on an irregular schedule.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use *file arrival triggers* to trigger a run of your job when new files arrive in an [external location](<../../06_Data_guides/cloud_storage/_index.md>) such as Amazon S3, Azure storage, or Google Cloud Storage. This feature is useful when a scheduled job's efficiency is compromised by irregular new data arrivals.

## Sections (read in order)

1. [How file arrival triggers work](<01_How_file_arrival_triggers_work.md>)
2. [Requirements](<02_Requirements.md>)
3. [Add a file arrival trigger](<03_Add_a_file_arrival_trigger.md>)
4. [Control how often runs are triggered](<04_Control_how_often_runs_are_trigger.md>)
5. [Discover and process files on arrival](<05_Discover_and_process_files_on_arri.md>)
6. [Limitations](<06_Limitations.md>)
