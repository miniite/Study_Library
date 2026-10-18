---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/jar_create/03_Code_requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure Databricks compatible JAR - Code requirements

[← Project setup](<02_Project_setup.md>) · [Configure logging for serverless compute →](<04_Configure_logging_for_serverless_c.md>) · section 3/4 of [Create an Azure Databricks compatible JAR](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Create a Azure Databricks-compatible JAR for Lakeflow Jobs: match JDK, Scala, and Spark versions, use the Databricks Spark session, and allowlist the JAR.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When writing your JAR code, follow these patterns to ensure compatibility with Databricks jobs.

### Use the Databricks Spark session

When running a JAR in a job, you must use the Spark session provided by Azure Databricks. The following code shows how to access the session from your code:

#### Java

```java
SparkSession spark = SparkSession.builder().getOrCreate();
```

#### Scala

```scala
val spark = SparkSession.builder().getOrCreate()
```

### Use supported thread pools with Unity Catalog

For JAR tasks on dedicated compute that access Unity Catalog data, use a supported thread pool in `org.apache.spark.util.ThreadUtils`, such as `ThreadUtils.newDaemonFixedThreadPool` or `ThreadUtils.newDaemonCachedThreadPool`.

Other thread pools are not supported, including `ForkJoinPool`, Scala parallel collections such as `.par`, `ThreadUtils.newForkJoinPool`, and any `ScheduledExecutorService` thread pool. See  [Limitations](<../../27_Unity_Catalog/requirements.md#limitations>).

### Use `try-finally` blocks for job cleanup

If you want code that reliably runs at the end of your job, for example, to clean up temporary files, use a `try-finally` block. Don't use a shutdown hook, because these don't run reliably in jobs.

Consider a JAR that consists of two parts:

- `jobBody()` which contains the main part of the job.
- `jobCleanup()` which must run after `jobBody()`, whether that function succeeds or returns an exception.

For example, `jobBody()` creates tables and `jobCleanup()` drops those tables.

The safe way to ensure that the clean-up method is called is to put a `try-finally` block in the code:

```scala
try {
  jobBody()
} finally {
  jobCleanup()
}
```

Don't try to clean up using `sys.addShutdownHook(jobCleanup)` or the following code:

```scala
// Do NOT clean up with a shutdown hook like this. This will fail.
val cleanupThread = new Thread { override def run = jobCleanup() }
Runtime.getRuntime.addShutdownHook(cleanupThread)
```

Azure Databricks manages Spark container lifetimes in a way that prevents shutdown hooks from running reliably.

### Read job parameters

Databricks passes parameters to your JAR job as a JSON string array. To use these parameters, inspect the `String` array passed into your `main` function.

For more details on parameters, see [Parameterize jobs](<../parameters_60d125.md>).

## Additional configuration

Depending on your compute type, you might need additional configuration:

- **Standard access mode**: For security reasons, an administrator must add Maven coordinates and paths for JAR libraries to an [allowlist](<../../18_Compute/allowlist.md>).
- **Serverless compute**: If your job accesses private resources (databases, APIs, storage), configure networking with a Network Connectivity Configuration (NCC). See [Serverless network security](<../../26_Security_compliance/serverless_network_security.md>).
