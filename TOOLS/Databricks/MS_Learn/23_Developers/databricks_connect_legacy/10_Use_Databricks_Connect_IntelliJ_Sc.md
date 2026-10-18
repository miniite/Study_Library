---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/10_Use_Databricks_Connect_IntelliJ_Sc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Use Databricks Connect - IntelliJ (Scala or Java)

[← Use Databricks Connect - sparklyr and RStudio Desktop](<09_Use_Databricks_Connect_sparklyr_an.md>) · [Use Databricks Connect - PyDev with Eclipse →](<11_Use_Databricks_Connect_PyDev_with.md>) · section 10/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

To use Databricks Connect with IntelliJ (Scala or Java), do the following:

1. Run `databricks-connect get-jar-dir`.
2. Point the dependencies to the directory returned from the command. Go to **File > Project Structure > Modules > Dependencies > '+' sign > JARs or Directories**.

   

   To avoid conflicts, we strongly recommend removing any other Spark installations from your classpath. If this is not possible, make sure that the JARs you add are at the front of the classpath. In particular, they must be ahead of any other installed version of Spark (otherwise you will either use one of those other Spark versions and run locally or throw a `ClassDefNotFoundError`).
3. Check the setting of the breakout option in IntelliJ. The default is **All** and will cause network timeouts if you set breakpoints for debugging. Set it to **Thread** to avoid stopping the background network threads.

   ![IntelliJ Thread](<../../_media/intelli_j_thread_8f09b8_85fa9d.png>)
