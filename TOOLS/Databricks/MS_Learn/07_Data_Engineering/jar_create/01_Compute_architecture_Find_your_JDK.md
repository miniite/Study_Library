---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/jar_create/01_Compute_architecture_Find_your_JDK"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure Databricks compatible JAR - Compute architecture + Find your JDK, Scala, and Spark versions

[← overview](<_index.md>) · [Project setup →](<02_Project_setup.md>) · section 1/4 of [Create an Azure Databricks compatible JAR](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Create a Azure Databricks-compatible JAR for Lakeflow Jobs: match JDK, Scala, and Spark versions, use the Databricks Spark session, and allowlist the JAR.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Compute architecture

**Serverless and standard compute** use [Spark Connect architecture](<../../18_Compute/lakeguard.md#lakeguard-architecture>) to isolate user code and enforce Unity Catalog governance. Databricks Connect includes the Spark Connect APIs. Serverless and standard compute don't support Spark Context or Spark RDD APIs directly. See [serverless limitations](<../../18_Compute/limitations/_index.md>) and [standard access mode limitations](<../../18_Compute/standard_limitations/_index.md>).

**Dedicated compute** uses the [classic Spark architecture](<../../18_Compute/lakeguard.md#classic-spark-architecture>) and includes all Spark APIs.

Match JDK, Scala, and Spark versions running on your compute

When you build a JAR, your JDK, Scala, and Spark versions must match the versions running on your compute. These three versions are interconnected - the Spark version determines the compatible Scala version, and both depend on a specific JDK version.

Follow these steps to find the correct versions for your compute type:

### Serverless

1. Use [serverless environment version](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/) 4 or higher
2. Find the Databricks Connect version, JDK, and Scala versions for your environment in the [serverless environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/) table.

### Standard

1. Click ![Cloud icon.](<../../_media/cloudicon_a54a8c_0b964b.svg>) **Compute** in the sidebar and select your compute to view the Databricks Runtime version
2. Use a Databricks Connect version that matches the Databricks Runtime major and minor version (for example, Databricks Runtime 17.3 → databricks-connect 17.x). Find the corresponding JDK and Scala versions in the [version support matrix](<../../23_Developers/requirements.md#versions>).

### Dedicated

1. Click ![Cloud icon.](<../../_media/cloudicon_a54a8c_0b964b.svg>) **Compute** in the sidebar and select your compute to view the Databricks Runtime version
2. Find the JDK, Scala, and Spark versions in the **System environment** section of the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for your Databricks Runtime version (for example, [Databricks Runtime 17.3 LTS](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/17.3lts#system-environment))

Note

Using mismatched JDK, Scala, or Spark versions can cause unexpected behavior or prevent your code from running.
