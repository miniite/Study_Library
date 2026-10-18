---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jar_compile"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/jar-compile"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Run Scala code on serverless compute

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/jar-compile)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to deploy Scala JARs on serverless compute using Databricks Connect for Scala
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/jar-compile](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/jar-compile); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial provides an overview of how to get started with Databricks Connect for Scala using serverless compute. It walks through building a Unity Catalog-enabled compute (either classic compute in standard access mode or serverless compute) compatible Scala JAR file.

Tip

To create a Scala project that is fully configured to deploy and run a JAR on serverless compute, you can use Declarative Automation Bundles. See [Build a Scala JAR using Declarative Automation Bundles](<scala_jar.md>).

## Requirements

Your local development environment must meet the requirements for Databricks Connect for Scala. See [Databricks Connect usage requirements](<requirements.md>), which includes the following:

- Java Development Kit (JDK)
- sbt
- Databricks CLI, configured for serverless compute:

  ```
  databricks auth login --configure-serverless --host <workspace-url>
  ```

## Step 1: Create a Scala project

First create a Scala project. When prompted, enter a project name, for example, `my-spark-app`.

```bash
sbt new scala/scala-seed.g8
```

## Step 2: Update the Scala and JDK versions

Before building your JAR, ensure the version of the Java Development Kit (JDK) and Scala that you use to compile your code are supported for serverless compute. For details on this requirement, see [Set JDK and Scala versions](<../07_Data_Engineering/jar_create/_index.md>).

For compatible versions, see the [version support matrix](<requirements.md#versions>).

The following configuration is for Scala 2.13 and JDK 17, which is compatible with dedicated or standard access compute with Databricks Runtime version 17 and [serverless environment version 4](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/four).

```
scalaVersion := "2.13.16"

javacOptions ++= Seq("-source", "17", "-target", "17")
scalacOptions ++= Seq("-release", "17")
```

## Step 3: Add Databricks Connect as a dependency

Add Databricks Connect as a dependency to build Scala JARs. For more information, see [Spark dependencies](<../07_Data_Engineering/jar_create/_index.md>).

In your Scala project's `build.sbt` build file, add the following reference to Databricks Connect.

```
scalaVersion := "2.13.16"
libraryDependencies += "com.databricks" %% "databricks-connect" % "17.3.+"

// To run with new JVM options, a fork is required, otherwise it uses the same options as the sbt process.
fork := true
javaOptions += "--add-opens=java.base/java.nio=ALL-UNNAMED"
```

## Step 4: Add other dependencies

Databricks recommends packaging your application and all dependent libraries into a single JAR file, also known as an *über* or *fat JAR*. Alternatively, you can install dependent libraries as [compute-scoped libraries](<../18_Compute/libraries/_index.md>) or in your serverless environment. For more information, see [Application dependencies](<../07_Data_Engineering/jar_create/02_Project_setup.md#application-dependencies>).

Important

Remove any dependency on Spark. Spark APIs are provided by Databricks Connect. For more information, see [Spark dependencies](<../07_Data_Engineering/jar_create/_index.md>).

## Step 5: Add Spark code

Create your main class in `src/main/scala/example/DatabricksExample.scala`. For details about using Spark session in your Scala code, see [Use the Databricks Spark session](<../07_Data_Engineering/jar_create/_index.md>).

```scala
package com.examples

import com.databricks.connect.DatabricksSession
import org.apache.spark.sql.{SparkSession}

object SparkJar {
  def main(args: Array[String]): Unit = {
    val spark: SparkSession = DatabricksSession.builder()
      .validateSession(false)
      .addCompiledArtifacts(SparkJar.getClass.getProtectionDomain.getCodeSource.getLocation.toURI)
      .getOrCreate()

    println(spark.version)
    println(spark.range(10).limit(3).collect().mkString(" "))
  }
}
```

## Step 6: Run and build your code

Next, run your code:

```bash
sbt run
```

Now create a `project/assembly.sbt` file with the following line, then build the project:

```
addSbtPlugin("com.eed3si9n" % "sbt-assembly" % "2.3.1")
```

```bash
sbt assembly
```

## Step 7: Deploy your JAR

Now deploy your JAR file using a JAR task from the UI or using Declarative Automation Bundles:

- [JAR task for jobs](<../07_Data_Engineering/jar.md>)
- [JAR task](<job_task_types.md#jar>).

Note

The JAR you created is also supported on standard compute. However, for standard compute an administrator must add Maven coordinates and paths for JAR libraries to an allowlist. See [Allowlist libraries and init scripts on compute with standard access mode (formerly shared access mode)](<../18_Compute/allowlist.md>).

Databricks recommends adding a whole volume instead of individual JARs to the allowlist.
