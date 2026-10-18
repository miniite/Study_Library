---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_jars_in_workflows/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and run JARs on serverless compute - Requirements

[← overview](<_index.md>) · [Step 1: Build a JAR →](<02_Step_1_Build_a_JAR.md>) · section 1/4 of [Create and run JARs on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Package Java or Scala code in a JAR and run it as a JAR task on serverless compute in a Lakeflow Job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To build a JAR, your local development environment must have the following installed:

- [sbt](https://www.scala-sbt.org/download/) 1.11.7 or higher for Scala JARs
- [Maven](https://maven.apache.org/install.html) 3.9.0 or higher for Java JARs
- JDK, Scala, and Databricks Connect versions that match your [serverless environment](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/). See [Dependency versions](#dependency-versions).

### Dependency versions

Important

To run on serverless compute without failures, your JAR Scala and JDK versions must exactly match the runtime Scala and JDK versions. See [Databricks Connect versions](<../../23_Developers/requirements.md#versions>).

The example on this page uses [serverless environment version 4](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/), so this page creates a JAR that:

- Is compiled against Scala 2.13; every dependency uses the `_2.13` suffix.
- Is compiled against JDK 17, class file version 61.
- Is compiled against Databricks Connect 17.3, the Spark API surface for serverless compute.
- Uses only public Spark APIs. It uses no RDDs and no Spark internals. See [Limitations](#limitations).
- Includes every dependency in the JAR or attached as a serverless environment library. See [Managing dependencies](#dependencies).

#### Limitations

Serverless compute uses [Spark Connect](<../../18_Compute/lakeguard.md#lakeguard-architecture>). Your JAR runs against a thin client library that exposes the public Spark APIs, while the Spark engine itself runs server-side. Code that bypasses the public API can't benefit from Catalyst optimization or [Photon](<../../18_Compute/photon.md>) acceleration, even on classic compute. RDD-based and internals-dependent code is generally slower than the equivalent DataFrame or SQL code.

The following aren't available:

- RDD API (`org.apache.spark.rdd.*`) and `SparkContext` / `JavaSparkContext`. Use `SparkSession.builder().getOrCreate()` and DataFrame/Dataset operations instead.
- Spark internal APIs (`org.apache.spark.catalyst.*`, `org.apache.spark.util.*`, `org.apache.spark.sql.util.*`, `org.apache.spark.sql.internal.*`). Code that imports these APIs fail with `NoClassDefFoundError`. Refactor to the public Spark API. If a third-party library uses internals, check whether it publishes a Spark Connect-compatible release.
- Native libraries (`.so`, `.dll`, JNI). Serverless compute does not permit writing native libraries to the file system. Libraries that unpack native binaries at startup fail with `UnsatisfiedLinkError`. Init scripts are not a workaround. Use a Java equivalent if one is available.

If your workload requires any of the above, run it on [standard or dedicated compute](<../../18_Compute/compute.md>) instead.
