---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/exploratory_data_analysis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/exploratory-data-analysis/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Exploratory data analysis on Azure Databricks: Tools and techniques

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/exploratory-data-analysis/)

<!-- explainer:start -->
> **From Microsoft Learn** - Explore data sets on Azure Databricks using built-in analysis and visualization tools in Databricks SQL and Databricks Runtime, including dashboards, notebook visualizations, and pre-installed Python libraries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/exploratory-data-analysis/](https://learn.microsoft.com/en-us/azure/databricks/exploratory-data-analysis/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Exploratory data analysis (EDA) on Azure Databricks uses built-in analysis and visualization tools in Databricks SQL and Databricks Runtime to summarize data sets, spot problems, and assess readiness for analysis.

## What is EDA and why is it useful?

Exploratory data analysis (EDA) includes methods for exploring data sets to summarize their main characteristics and identify any problems with the data. Using statistical methods and visualizations, you can learn about a data set to determine its readiness for analysis and inform what techniques to apply for data preparation. EDA can also influence which algorithms you choose to apply for training ML models.

## What are the EDA tools in Azure Databricks?

Azure Databricks has built-in analysis and visualization tools in both Databricks SQL and in Databricks Runtime. For an illustrated list of the types of visualizations available in Azure Databricks, see [Notebook and SQL editor visualization types](<visualization_types/_index.md>).

### EDA in Databricks SQL

Here are some helpful articles about data visualization and exploration tools in Databricks SQL:

- [Visualize queries and create a dashboard](<../16_Business_intelligence/create_dashboard/_index.md>)
- [Create data visualizations](<visualizations.md>)

### EDA in Databricks Runtime

Databricks Runtime provides a pre-built environment that has popular data exploration libraries already installed. You can see the list of the built-in libraries in the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

In addition, the following articles show examples of visualization tools in Databricks Runtime:

- [Create data visualizations in Databricks notebooks](<visualizations.md>)
- [Tutorial: EDA techniques using Databricks notebooks](<eda_tutorial/_index.md>)

In a Databricks Python notebook, you can combine SQL and Python to explore data. When you run code in a SQL language cell in a Python notebook, the table results are automatically made available as a Python DataFrame. For details, see [Explore SQL cell results in Python notebooks](<../20_Notebooks/notebooks_code/_index.md>).
