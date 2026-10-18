---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/spark_submit/01_Why_Spark_Submit_is_deprecated_Dep"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark Submit task deprecation notice and migration guide - Why Spark Submit is deprecated + Deprecation measures

[← overview](<_index.md>) · [Migrate JVM workloads to JAR tasks →](<02_Migrate_JVM_workloads_to_JAR_tasks.md>) · section 1/3 of [Spark Submit task deprecation notice and migration guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Deprecation notice for the Spark Submit task type, with guidance for migrating JVM workloads to JAR tasks and R workloads to notebook tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Why Spark Submit is deprecated

The **Spark Submit** task type is being deprecated due to technical limitations and feature gaps that are not in the [JAR](<../jar.md>), [Notebook](<../notebook.md>), or [Python script](<../python_script.md>) tasks. These tasks offer better integration with Databricks features, improved performance, and greater reliability.

Databricks is implementing the following measures in connection with the deprecation:

- **Restricted creation**: Only users who have used **Spark Submit** tasks in the preceding month, starting in November 2025, can create new **Spark Submit** tasks. If you need an exception, contact your account support.
- **Databricks Runtime version restrictions**: **Spark Submit** usage is restricted to existing Databricks Runtime versions and maintenance releases. Existing Databricks Runtime versions with **Spark Submit** continue to receive security and bugfix maintenance releases until the feature is shut down completely. Databricks Runtime 17.3+ and 18.x+ do not support this task type.
- **UI warnings**: Warnings appear throughout the Databricks UI where **Spark Submit** tasks are in use, and communications are sent to workspace administrators in accounts of existing users.
