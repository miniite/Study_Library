---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/spark_submit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark Submit task deprecation notice and migration guide

**Learn page, split into 3 sections** · `upgrade-and-migration-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit)

<!-- explainer:start -->
> **From Microsoft Learn** - Deprecation notice for the Spark Submit task type, with guidance for migrating JVM workloads to JAR tasks and R workloads to notebook tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

The **Spark Submit** task is deprecated and pending removal. Usage of this task type is disallowed for new use cases and strongly discouraged for existing customers. See [Spark Submit (legacy)](<../spark_submit_legacy.md>) for the original documentation for this task type. Keep reading for migration instructions.

## Sections (read in order)

1. [Why Spark Submit is deprecated + Deprecation measures](<01_Why_Spark_Submit_is_deprecated_Dep.md>)
2. [Migrate JVM workloads to JAR tasks](<02_Migrate_JVM_workloads_to_JAR_tasks.md>)
3. [Find jobs that use Spark Submit tasks](<03_Find_jobs_that_use_Spark_Submit_ta.md>)
