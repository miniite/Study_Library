---
id: "TOOLS/Databricks/MS_Learn/23_Developers/migrate_aa074e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to Databricks Connect for Scala

**Learn page** · `upgrade-and-migration-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/migrate)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to migrate to Databricks Connect for Scala. Databricks Connect allows you to connect popular applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/migrate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks Connect for Databricks Runtime 13.3 LTS and above for Scala is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This article describes how to migrate from Databricks Connect for Databricks Runtime 12.2 LTS and below to Databricks Connect for Databricks Runtime 13.3 LTS and above for Scala. Databricks Connect enables you to connect popular IDEs, notebook servers, and custom applications to Azure Databricks clusters. See [Databricks Connect](<databricks_connect_fba110.md>).

Before you begin to use Databricks Connect, you must [set up the Databricks Connect client](<install_be563c.md>).

For the Python version of this article, see [Migrate to Databricks Connect for Python](<migrate.md>).

## Migrate your Scala project

1. Install the correct version of the Java Development Kit (JDK) and Scala as listed in the [installation requirements](<requirements.md#versions>) to match your Azure Databricks cluster, if it is not already installed locally.
2. In your Scala project's build file such as `build.sbt` for `sbt`, `pom.xml` for Maven, or `build.gradle` for Gradle, update the following reference to the Databricks Connect client:

   ### Sbt

   ```
   libraryDependencies += "com.databricks" % "databricks-connect" % "14.0.0"
   ```

   ### Maven

   ```xml
   <dependency>
     <groupId>com.databricks</groupId>
     <artifactId>databricks-connect</artifactId>
     <version>14.0.0</version>
   </dependency>
   ```

   ### Gradle

   ```
   implementation 'com.databricks.databricks-connect:14.0.0'
   ```

   Replace `14.0.0` with the version of the Databricks Connect library that matches the Databricks Runtime version on your cluster. You can find the Databricks Connect library version numbers in the [Maven central repository (for Databricks Runtime 16.4 LTS and below)](https://central.sonatype.com/artifact/com.databricks/databricks-connect/versions) or the [Maven central repository (for Databricks Runtime 17.0 and above)](https://central.sonatype.com/artifact/com.databricks/databricks-connect_2.13/versions).
3. Update your Scala code to initialize the `spark` variable (which represents an instantiation of the `DatabricksSession` class, similar to `SparkSession` in Spark). For code examples, see [Code examples for Databricks Connect for Scala](<examples_a21498.md>).
