---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_apps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Develop a Databricks app locally with Databricks Connect

**Learn page, split into 3 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps)

<!-- explainer:start -->
> **From Microsoft Learn** - Complete a tutorial that demonstrates how to develop a Databricks app that uses Databricks Connect for Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps lets you create secure data and AI applications on the Databricks platform that you can easily share with users. By developing a Databricks app with PySpark and Databricks Connect, you can leverage the power of Apache Spark in your app. Similar to a JDBC driver, Databricks Connect can be embedded in any application to interact with Databricks. In addition, Databricks Connect provides the full expressiveness of Python through PySpark, enabling you to run all data transformations with Spark on Databricks compute.

For more information about apps and Databricks Connect, see [Databricks Apps](<../../19_Apps/databricks_apps.md>) and [Databricks Connect](<../databricks_connect_fba110.md>).

This tutorial walks through creating a simple Databricks app in the Databricks workspace, then developing it locally using Databricks Connect. The app runs on serverless compute with Python 3.11 and Databricks Connect 15.4.\*. To use a different version, the Python version and Databricks Connect versions must be compatible. See [Databricks Connect versions](<../requirements.md#databricks-connect-versions>).

Tip

For a more advanced sample app that uses Databricks Connect, see the [Databricks Demos GitHub repository](https://github.com/databricks-demos/dbconnect-examples/tree/main/python/Plotly).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 5: Modify the app and test locally](<02_Step_5_Modify_the_app_and_test_loc.md>)
3. [Step 6: Redeploy the app](<03_Step_6_Redeploy_the_app.md>)
