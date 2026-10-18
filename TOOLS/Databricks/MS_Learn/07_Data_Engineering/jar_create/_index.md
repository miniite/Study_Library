---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/jar_create"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure Databricks compatible JAR

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a Azure Databricks-compatible JAR for Lakeflow Jobs: match JDK, Scala, and Spark versions, use the Databricks Spark session, and allowlist the JAR.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/jar-create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Java archive (JAR) packages Java or Scala code for deployment in Lakeflow Jobs. Meet the JAR compatibility requirements and configure your project for the target compute type.

Tip

For automated deployment and continuous integration workflows, use Declarative Automation Bundles to create a project from a template with pre-configured build and deployment settings. See [Build a Scala JAR using Declarative Automation Bundles](<../../23_Developers/scala_jar.md>) and [Bundle that uploads a JAR file to Unity Catalog](<../../23_Developers/examples_aa3d9c/_index.md>). This page describes the manual approach for understanding JAR requirements and custom configurations.

At a high level, your JAR must meet the following requirements for compatibility:

- **Match versions**: Use the same Java Development Kit (JDK), Scala, and Spark versions as your compute
- **Provide dependencies**: Include required libraries in your JAR or install them on your compute
- **Use the Databricks Spark session**: Call `SparkSession.builder().getOrCreate()` to access the session
- **Use supported thread pools** (dedicated compute with Unity Catalog only): Use a supported `ThreadUtils` thread pool, such as `ThreadUtils.newDaemonFixedThreadPool`. Other thread pools are not supported.
- **Allowlist your JAR** (standard compute only): Add your JAR to the [allowlist](<../../18_Compute/allowlist.md>)

## Sections (read in order)

1. [Compute architecture + Find your JDK, Scala, and Spark versions](<01_Compute_architecture_Find_your_JDK.md>)
2. [Project setup](<02_Project_setup.md>)
3. [Code requirements](<03_Code_requirements.md>)
4. [Configure logging for serverless compute](<04_Configure_logging_for_serverless_c.md>)
