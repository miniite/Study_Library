---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below

**Learn page, split into 20 sections** · `archived` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Databricks Connect for Databricks Runtime 12.2 LTS and below is deprecated. Databricks Runtime 12.2 LTS and all earlier LTS versions have reached end of support. Use [Databricks Connect for Databricks Runtime 13.3 LTS and above](<../databricks_connect_fba110.md>) instead. For information on migrating from Databricks Connect for Databricks Runtime 12.2 LTS and below to Databricks Connect for Databricks Runtime 13.3 LTS and above, see [Migrate to Databricks Connect for Python](<../migrate.md>) or [Migrate to Databricks Connect for Scala](<../migrate_aa074e.md>).

Databricks Connect allows you to connect popular IDEs such as Visual Studio Code and PyCharm, notebook servers, and other custom applications to Azure Databricks clusters.

This article explains how Databricks Connect works, walks you through the steps to get started with Databricks Connect, explains how to troubleshoot issues that may arise when using Databricks Connect, and differences between running using Databricks Connect versus running in an Azure Databricks notebook.

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [Requirements](<02_Requirements.md>)
3. [Set up the client](<03_Set_up_the_client.md>)
4. [Use Databricks Connect - In this section:](<04_Use_Databricks_Connect_In_this_sec.md>)
5. [Use Databricks Connect - JupyterLab](<05_Use_Databricks_Connect_JupyterLab.md>)
6. [Use Databricks Connect - Classic Jupyter Notebook](<06_Use_Databricks_Connect_Classic_Jup.md>)
7. [Use Databricks Connect - PyCharm](<07_Use_Databricks_Connect_PyCharm.md>)
8. [Use Databricks Connect - SparkR and RStudio Desktop](<08_Use_Databricks_Connect_SparkR_and.md>)
9. [Use Databricks Connect - sparklyr and RStudio Desktop](<09_Use_Databricks_Connect_sparklyr_an.md>)
10. [Use Databricks Connect - IntelliJ (Scala or Java)](<10_Use_Databricks_Connect_IntelliJ_Sc.md>)
11. [Use Databricks Connect - PyDev with Eclipse](<11_Use_Databricks_Connect_PyDev_with.md>)
12. [Use Databricks Connect - Eclipse](<12_Use_Databricks_Connect_Eclipse.md>)
13. [Use Databricks Connect - SBT](<13_Use_Databricks_Connect_SBT.md>)
14. [Use Databricks Connect - Spark shell](<14_Use_Databricks_Connect_Spark_shell.md>)
15. [Code examples](<15_Code_examples.md>)
16. [Work with dependencies](<16_Work_with_dependencies.md>)
17. [Access Databricks Utilities](<17_Access_Databricks_Utilities.md>)
18. [Troubleshooting](<18_Troubleshooting.md>)
19. [Authentication using Microsoft Entra ID tokens](<19_Authentication_using_Microsoft_Ent.md>)
20. [Limitations](<20_Limitations.md>)
