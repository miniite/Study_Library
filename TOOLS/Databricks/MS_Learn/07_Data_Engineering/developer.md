---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/developer"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline developer reference

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/)

<!-- explainer:start -->
> **From Microsoft Learn** - Developer reference for Lakeflow pipelines: implement pipelines with the Python or SQL interface, manage dependencies, develop locally, and use metaprogramming.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Implement data loading and transformations in Lakeflow pipelines with queries that define streaming tables and materialized views. Lakeflow pipelines support both SQL and Python interfaces. Because they provide equivalent functionality for most data processing use cases, you can choose whichever interface you are most comfortable with. For help deciding, see [Choose between SQL and Python](<sql_vs_python.md>).

## Python development

Create pipelines using Python code.

| Topic | Description |
| --- | --- |
| [Develop pipeline code with Python](<python_dev/_index.md>) | An overview of developing pipelines in Python. |
| [Lakeflow pipelines Python language reference](<python_ref.md>) | Python reference documentation for the `pipelines` module. |
| [Manage Python dependencies for pipelines](<external_dependencies.md>) | Instructions for managing Python libraries in pipelines. |
| [Import Python modules from Git folders or workspace files](<import_workspace_files.md>) | Instructions for using Python modules that you have stored in Azure Databricks. |

## SQL development

Create pipelines using SQL code.

| Topic | Description |
| --- | --- |
| [Develop Lakeflow pipelines code with SQL](<sql_dev/_index.md>) | An overview of developing pipelines in SQL. |
| [Pipeline SQL language reference](<sql_ref.md>) | Reference documentation for SQL syntax for Lakeflow pipelines. |
| [Standalone materialized views and streaming tables](<../09_Data_warehousing/mv_st.md>) | Use Databricks SQL to work with pipelines. |

## Other development topics

The following topics describe other ways to develop pipelines.

| Topic | Description |
| --- | --- |
| [Convert a pipeline into a bundle project](<convert_to_dab/_index.md>) | Convert an existing pipeline to a bundle, which allows you to manage your data processing configuration in a source-controlled YAML file for easier maintenance and automated deployments to target environments. |
| Metaprogramming with Lakeflow pipelines | [Create pipelines with sdp-meta](<sdp_meta.md>). Use the open source `sdp-meta` library to automate the creation of pipelines with a metadata-driven framework. [Tutorial: Create multiple flows with different parameters](<ldp_metaprogramming.md>). Create multiple flows in a loop in Python. |
| [Develop pipeline code in your local development environment](<develop_locally.md>) | An overview of options for developing pipelines locally. |
