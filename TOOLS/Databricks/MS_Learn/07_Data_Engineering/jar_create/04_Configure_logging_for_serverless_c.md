---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/jar_create/04_Configure_logging_for_serverless_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure Databricks compatible JAR - Configure logging for serverless compute

[← Code requirements](<03_Code_requirements.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create an Azure Databricks compatible JAR](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Create a Azure Databricks-compatible JAR for Lakeflow Jobs: match JDK, Scala, and Spark versions, use the Databricks Spark session, and allowlist the JAR.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On serverless compute, the SLF4J logging API uses a no-operation (NOP) backend by default. This means log messages from libraries and application code that use SLF4J are silently discarded.

To route SLF4J log output to the Log4j 2 backend, you must add the `log4j-slf4j2-impl` bridge to your fat JAR or as a separate JAR dependency on your job. The serverless environment includes the Log4j 2 backend (`log4j-api` and `log4j-core`), but the bridge that connects SLF4J to Log4j is not on the user classpath by default.

The bridge version must match the `log4j-api` version shipped in your [serverless environment version](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/). For example, [environment version 5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five) uses `log4j-api` version `2.20.0`, so you must add `log4j-slf4j2-impl` version `2.20.0`.

### Option 1: Include the bridge in your fat JAR

Add `log4j-slf4j2-impl` as a compile dependency so it is packaged into your fat JAR:

#### Sbt

In `build.sbt`:

```scala
libraryDependencies += "org.apache.logging.log4j" % "log4j-slf4j2-impl" % "2.20.0"
```

#### Maven

In `pom.xml`:

```xml
<dependency>
  <groupId>org.apache.logging.log4j</groupId>
  <artifactId>log4j-slf4j2-impl</artifactId>
  <version>2.20.0</version>
</dependency>
```

### Option 2: Add the bridge as a separate JAR dependency on the job

Instead of packaging the bridge in your fat JAR, you can add it as a separate library dependency when you configure your JAR task. In the task configuration under **Environment and Libraries**, add a JAR dependency using the Maven coordinate:

```
org.apache.logging.log4j:log4j-slf4j2-impl:2.20.0
```

For details on adding JAR dependencies to serverless jobs, see [Configure the serverless environment](<../../18_Compute/dependencies/_index.md>).

Note

Do not include `log4j-api` or `log4j-core` in your fat JAR. These libraries are already provided by the serverless runtime, and bundling them can cause version conflicts.

## Additional resources

- Learn how to [use a jar in a job](<../use_jars_in_workflows/_index.md>).
- Learn about [Databricks Connect](<../../23_Developers/databricks_connect_fba110.md>).
- Learn about [Scala in Databricks](<../../23_Developers/scala.md>).
