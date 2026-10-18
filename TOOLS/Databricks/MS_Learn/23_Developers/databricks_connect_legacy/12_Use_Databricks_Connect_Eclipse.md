---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/12_Use_Databricks_Connect_Eclipse"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Use Databricks Connect - Eclipse

[← Use Databricks Connect - PyDev with Eclipse](<11_Use_Databricks_Connect_PyDev_with.md>) · [Use Databricks Connect - SBT →](<13_Use_Databricks_Connect_SBT.md>) · section 12/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

To use Databricks Connect and Eclipse, do the following:

1. Run `databricks-connect get-jar-dir`.
2. Point the external JARs configuration to the directory returned from the command. Go to **Project menu > Properties > Java Build Path > Libraries > Add External Jars**.

   ![Eclipse external JAR configuration](<../../_media/eclipse_45d2f4_7d1f7d.png>)

   To avoid conflicts, we strongly recommend removing any other Spark installations from your classpath. If this is not possible, make sure that the JARs you add are at the front of the classpath. In particular, they must be ahead of any other installed version of Spark (otherwise you will either use one of those other Spark versions and run locally or throw a `ClassDefNotFoundError`).

   ![Eclipse Spark configuration](<../../_media/eclipse2_f85369_323914.png>)
