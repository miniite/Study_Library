---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Jobs system table reference

**Learn page, split into 11 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs)

<!-- explainer:start -->
> **From Microsoft Learn** - Query the system.lakeflow tables to monitor Lakeflow Jobs and pipelines across your account, with schemas, SCD2 query patterns, and joins for cost analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The `lakeflow` schema was previously known as `workflow`. The content of both schemas is identical.

The `lakeflow` system tables record job and pipeline activity in your account. These tables include records from all workspaces in your account deployed in the same cloud region. To see records from another region, you must view the tables from a workspace deployed in that region.

## Sections (read in order)

1. [Requirements + Available jobs tables](<01_Requirements_Available_jobs_tables.md>)
2. [Detailed schema reference - Query an SCD2 table](<02_Detailed_schema_reference_Query_an.md>)
3. [Detailed schema reference - Jobs table schema](<03_Detailed_schema_reference_Jobs_tab.md>)
4. [Detailed schema reference - Job task table schema](<04_Detailed_schema_reference_Job_task.md>)
5. [Detailed schema reference - Job run timeline table schema](<05_Detailed_schema_reference_Job_run.md>)
6. [Detailed schema reference - Job task run timeline table schema](<06_Detailed_schema_reference_Job_task.md>)
7. [Detailed schema reference - Pipelines table schema](<07_Detailed_schema_reference_Pipeline.md>)
8. [Detailed schema reference - Pipeline update timeline table schema](<08_Detailed_schema_reference_Pipeline.md>)
9. [Common join patterns](<09_Common_join_patterns.md>)
10. [Troubleshooting](<10_Troubleshooting.md>)
11. [Reference values](<11_Reference_values.md>)
