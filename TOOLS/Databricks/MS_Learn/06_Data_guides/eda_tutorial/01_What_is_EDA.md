---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/eda_tutorial/01_What_is_EDA"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: EDA techniques using Databricks notebooks - What is EDA?

[← overview](<_index.md>) · [Download the dataset and import CSV file →](<02_Download_the_dataset_and_import_CS.md>) · section 1/7 of [Tutorial: EDA techniques using Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Conduct exploratory data analysis (EDA) in a Azure Databricks notebook with Python: load and clean data, explore with the output table, and visualize trends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial](https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Exploratory data analysis (EDA) is a critical initial step in the data science process that involves analyzing and visualizing data to:

- Uncover its main characteristics.
- Identify patterns and trends.
- Detect anomalies.
- Understand relationships between variables.

EDA provides insights into the dataset, facilitating informed decisions about further statistical analyses or modeling.

With Azure Databricks notebooks, data scientists can perform EDA using familiar tools. For example, this tutorial uses some common Python libraries to handle and plot data, including:

- **Numpy**: a fundamental library for numerical computing, providing support for arrays, matrices, and a wide range of mathematical functions to operate on these data structures.
- **pandas**: a powerful data manipulation and analysis library, built on top of NumPy, that offers data structures like DataFrames to handle structured data efficiently.
- **Plotly**: an interactive graphing library that enables the creation of high-quality, interactive visualizations for data analysis and presentation.
- **Matplotlib**: a comprehensive library for creating static, animated, and interactive visualizations in Python.

Azure Databricks also provides built-in features to help you explore your data within the notebook output, such as filtering and searching data within tables, and zooming in on visualizations. You can also use Genie Code to help you write code for EDA.

## Requirements

To complete this tutorial, you need the following:

- You must have permission to use an existing compute resource or create a new compute resource. See [Compute](<../../18_Compute/compute.md>).
- [Optional] This tutorial describes how to use Genie Code to help you generate code. See [Use Genie Code](<../../11_Genie/features_capabilities.md>) for more information.
