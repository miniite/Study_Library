---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/07_Use_Databricks_Connect_PyCharm"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Use Databricks Connect - PyCharm

[← Use Databricks Connect - Classic Jupyter Notebook](<06_Use_Databricks_Connect_Classic_Jup.md>) · [Use Databricks Connect - SparkR and RStudio Desktop →](<08_Use_Databricks_Connect_SparkR_and.md>) · section 7/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

The configuration script for Databricks Connect automatically adds the package to your project configuration.

#### Python 3 clusters

1. When you create a PyCharm project, select **Existing Interpreter**. From the drop-down menu, select the Conda environment you created (see [Requirements](#requirements)).

   ![Select interpreter](<../../_media/interpreter_e9845b_801e72.png>)
2. Go to **Run > Edit Configurations**.
3. Add `PYSPARK_PYTHON=python3` as an environment variable.

   
