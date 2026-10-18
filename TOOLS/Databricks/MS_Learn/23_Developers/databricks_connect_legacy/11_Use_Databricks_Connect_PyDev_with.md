---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/11_Use_Databricks_Connect_PyDev_with"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Use Databricks Connect - PyDev with Eclipse

[← Use Databricks Connect - IntelliJ (Scala or Java)](<10_Use_Databricks_Connect_IntelliJ_Sc.md>) · [Use Databricks Connect - Eclipse →](<12_Use_Databricks_Connect_Eclipse.md>) · section 11/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

To use Databricks Connect and [PyDev](https://www.pydev.org/manual_101_install.html) with [Eclipse](https://www.eclipse.org/downloads), follow these instructions.

1. Start Eclipse.
2. Create a project: click **File > New > Project > PyDev > PyDev Project**, and then click **Next**.
3. Specify a **Project name**.
4. For **Project contents**, specify the path to your Python virtual environment.
5. Click **Please configure an interpreter before proceeding**.
6. Click **Manual config**.
7. Click **New > Browse for python/pypy exe**.
8. Browse to and select select the full path to the Python interpreter that is referenced from the virtual environment, and then click **Open**.
9. In the **Select interpreter** dialog, click **OK**.
10. In the **Selection needed** dialog, click **OK**.
11. In the **Preferences** dialog, click **Apply and Close**.
12. In the **PyDev Project** dialog, click **Finish**.
13. Click **Open Perspective**.
14. Add to the project a Python code (`.py`) file that contains either the [example code](#example-code-legacy) or your own code. If you use your own code, at minimum you must instantiate an instance of `SparkSession.builder.getOrCreate()`, as shown in the [example code](#example-code-legacy).
15. With the Python code file open, set any breakpoints where you want your code to pause while running.
16. Click **Run > Run** or **Run > Debug**.

For more specific run and debug instructions, see [Running a Program](https://www.pydev.org/manual_101_run.html).
