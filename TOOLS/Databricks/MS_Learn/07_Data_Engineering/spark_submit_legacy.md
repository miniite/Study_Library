---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/spark_submit_legacy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark Submit (legacy, deprecated, removal planned for mid-2026)

**Learn page** · `archived` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit-legacy)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a legacy Spark Submit task in a Lakeflow Job. This task type is deprecated and pending removal; use a JAR task instead.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit-legacy](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/spark-submit-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Spark Submit** task type is a legacy pattern for configuring JARs as tasks.

Warning

The Spark Submit task is deprecated and pending removal in mid-2026. Usage of this task type is disallowed for new use cases and strongly discouraged for existing customers. Databricks recommends using the **JAR** task instead for JVM workloads. See [JAR task for jobs](<jar.md>).

## Limitations

- You can only run spark-submit tasks on new clusters.
- You must upload your JAR file to a location or Maven repository compatible with your compute configuration. See [Java and Scala library support](<../18_Compute/libraries/_index.md>).
- You cannot access JAR files stored in volumes.
- Spark-submit does not support cluster autoscaling. To learn more about autoscaling, see [Cluster autoscaling](<../18_Compute/configure/_index.md>).
- Spark-submit does not support cluster auto-termination. Spark applications launched using Spark-submit should explicitly call `System.exit` when they have completed.
- Spark-submit does not support [Databricks Utilities (`dbutils`) reference](<../23_Developers/databricks_utils/_index.md>). To use Databricks Utilities, use JAR tasks instead.
- If you use a Unity Catalog-enabled cluster, spark-submit is supported only if the cluster uses the dedicated access mode. Standard access mode is not supported. See [Access modes](<../18_Compute/configure/_index.md>).
- Structured Streaming jobs should never have maximum concurrent runs set to greater than 1. Streaming jobs should be set to run using the cron expression `"* * * * * ?"` (every minute). Because a streaming task runs continuously, it should always be the final task in a job.

## Configure a Spark Submit task

Add a `Spark Submit` task from the **Tasks** tab in the Jobs UI by doing the following:

1. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) **Add task**.
2. Enter a name into the **Task name** field.
3. In the **Type** drop-down menu, select `Spark Submit`.
4. Use **Compute** to configure a cluster that supports the logic in your task.
5. Use the **Parameters** text box to provide all arguments and configurations necessary to run your task as a JSON array of strings.

   - The first three arguments are used to identify the main class to run in a JAR at a specified path, as in the following example:

     ```json
     ["--class", "org.apache.spark.mainClassName", "dbfs:/Filestore/libraries/jar_path.jar"]
     ```
   - You cannot override the `master`, `deploy-mode`, and `executor-cores` settings configured by Azure Databricks
   - Use `--jars` and `--py-files` to add dependent Java, Scala, and Python libraries.
   - Use `--conf` to set Spark configurations.
   - The `--jars`, `--py-files`, `--files` arguments support DBFS paths.
   - By default, the Spark submit job uses all available memory, excluding memory reserved for Azure Databricks services. You can set `--driver-memory`, and `--executor-memory` to a smaller value to leave some room for off-heap usage.
6. Click **Save task**.
