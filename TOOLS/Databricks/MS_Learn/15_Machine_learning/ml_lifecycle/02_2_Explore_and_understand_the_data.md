---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_lifecycle/02_2_Explore_and_understand_the_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Machine learning lifecycle - 2. Explore and understand the data

[← 1. Scope the use case and define success](<01_1_Scope_the_use_case_and_define_su.md>) · [3. Prepare data and features →](<03_3_Prepare_data_and_features.md>) · section 2/8 of [Machine learning lifecycle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Understand the end-to-end ML lifecycle on Databricks, from use-case scoping and data preparation through training, evaluation, staging, production deployment, and ongoing monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before preparing features or training a model, explore the data to understand its structure, quality, and relationship to the prediction target. **Exploratory data analysis (EDA)** is the process of summarizing and visualizing a dataset to surface distributions, correlations, missing values, and outliers that shape downstream modeling decisions.

Early on, decide how to verify you have valid test data that is held back from training. Even during EDA, beware making modeling decisions based on your test data.

EDA answers questions that inform the rest of the lifecycle:

- Which inputs are most predictive of the target, and are any of them unavailable at serving time?
- Are there missing values, outliers, or skewed distributions that require cleaning or transformation?
- Is the dataset large enough, and representative enough, to learn the target pattern?

Azure Databricks simplifies EDA with interactive, collaborative, and AI-assisted tools. Explore your data using natural language chat, UIs, or code, and collaborate through both real-time co-editing and Git-based code sharing:

- [Notebooks](<../../20_Notebooks/notebooks.md>) provide collaborative spaces for exploration, visualization, and documentation.
- [Dashboards](<../../16_Business_intelligence/dashboards.md>) provide SQL and visualization-based exploration.
- [Genie Chat](<../../11_Genie/chat/_index.md>) provides a full-page, natural-language interface for asking data questions.
- [Genie Code](<../../11_Genie/ds_agent.md>) can perform fully automated EDA or act as an interactive assistant.
