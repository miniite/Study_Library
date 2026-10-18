---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/spark_submit/02_Migrate_JVM_workloads_to_JAR_tasks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark Submit task deprecation notice and migration guide - Migrate JVM workloads to JAR tasks

[← Why Spark Submit is deprecated + Deprecation measures](<01_Why_Spark_Submit_is_deprecated_Dep.md>) · [Find jobs that use Spark Submit tasks →](<03_Find_jobs_that_use_Spark_Submit_ta.md>) · section 2/3 of [Spark Submit task deprecation notice and migration guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Deprecation notice for the Spark Submit task type, with guidance for migrating JVM workloads to JAR tasks and R workloads to notebook tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For JVM workloads, migrate your **Spark Submit** tasks to JAR tasks. JAR tasks provide better feature support and integration with Databricks.

Follow these steps to migrate:

1. Create a new JAR task in your job.
2. From your **Spark Submit** task parameters, identify the first three arguments. They generally follow this pattern: `["--class", "org.apache.spark.mainClassName", "dbfs:/path/to/jar_file.jar"]`
3. Remove the `--class` parameter.
4. Set the main class name (for example, `org.apache.spark.mainClassName`) as the **Main class** for your JAR task.
5. Provide the path to your JAR file (for example, `dbfs:/path/to/jar_file.jar`) in the JAR task configuration.
6. Copy any remaining arguments from your **Spark Submit** task to the JAR task parameters.
7. Run the JAR task and verify it works as expected.

For detailed information on configuring JAR tasks, see [JAR task](<../jar.md>).

## Migrate R workloads

If you're launching an R script directly from a **Spark Submit** task, multiple migration paths are available.

### Option A: Use Notebook tasks

Migrate your R script to a Databricks notebook. Notebook tasks support a full set of features, including cluster autoscaling, and provide better integration with the Databricks platform.

### Option B: Bootstrap R scripts from a Notebook task

Use a [Notebook](<../notebook.md>) task to bootstrap your R scripts. Create a notebook with the following code and reference your R file as a job parameter. Modify to add parameters used by your R script, if needed:

```r
dbutils.widgets.text("script_path", "", "Path to script")
script_path <- dbutils.widgets.get("script_path")
source(script_path)
```
