---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_jars_in_workflows"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and run JARs on serverless compute

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows)

<!-- explainer:start -->
> **From Microsoft Learn** - Package Java or Scala code in a JAR and run it as a JAR task on serverless compute in a Lakeflow Job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Databricks strongly recommends Declarative Automation Bundles instead of building and deploying JARs manually as described on this page. Declarative Automation Bundles makes it easy to create a project from a template that has the correct Scala, JDK, and Databricks Connect versions already configured for serverless, and also enables simple deployment of the JAR to the Databricks workspace. See [Build a Scala JAR with Declarative Automation Bundles](<../../23_Developers/scala_jar.md>).

A [Java archive](https://en.wikipedia.org/wiki/JAR_(file_format)) (JAR) packages Java or Scala code into a single file. Create a JAR with Spark code and deploy it as a JAR task on [serverless compute](<../run_serverless_jobs/_index.md>) in a Lakeflow Job.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Build a JAR](<02_Step_1_Build_a_JAR.md>)
3. [Step 2: Create a job to run the JAR](<03_Step_2_Create_a_job_to_run_the_JAR.md>)
4. [Troubleshooting](<04_Troubleshooting.md>)
