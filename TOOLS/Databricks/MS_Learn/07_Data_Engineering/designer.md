---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/designer"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakeflow Designer

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/designer/)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakeflow Designer is a no-code canvas in Azure Databricks for preparing and exploring data, where every workflow is backed by governed, production-ready code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/](https://learn.microsoft.com/en-us/azure/databricks/designer/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow Designer is a visual, no-code, AI-native experience for data preparation and analytics. Built directly in Azure Databricks, it lets users prepare and explore data through a drag-and-drop canvas and natural language. The workflows you build, called visual data preps, are backed by production-ready code and fully governed by Unity Catalog, so your work moves smoothly from prototype to production, with no need to reverse-engineer or rebuild.

| Task | Description |
| --- | --- |
| [What is Lakeflow Designer?](<what_is_lakeflow_designer.md>) | Learn the concepts of Lakeflow Designer. |
| [Create a visual data prep in Lakeflow Designer](<build_transformation/_index.md>) | Learn how to create a visual data prep in Lakeflow Designer. |
| [Move a visual data prep file to production](<production.md>) | Learn how to bring a visual data prep to production with Git, jobs, and Declarative Automation Bundles. |
| [Ingest data into Lakeflow Designer](<ingest_data.md>) | Learn how to ingest data into a visual data prep. |
| [Built-in operators in Lakeflow Designer](<built_in_operators/_index.md>) | Learn about the built-in operators available in a visual data prep. |
| [User-defined operators in Lakeflow Designer](<user_operators/_index.md>) | Learn how to create your own user-defined operators for use in Lakeflow Designer. |

## User-defined operators

You can create your own user-defined operators for use in Lakeflow Designer.

| Task | Description |
| --- | --- |
| [User-defined operators in Lakeflow Designer](<user_operators/_index.md>) | Overview of creating user-defined operators. |
| [User-defined operator YAML reference](<operators_yaml_ref/_index.md>) | A complete reference to the YAML schema for user-defined operators. |
| [Tutorial: Compound interest calculator operator](<tutorial_compound_interest_udf.md>) | Build a user-defined operator that calculates compound interest, using Python in a Unity Catalog user-defined function (UDF). |
| [Tutorial: K-means clustering](<tutorial_kmeans_clustering_udtf/_index.md>) | Build a user-defined operator that uses K-means clustering, using Python in a Unity Catalog user-defined table function (UDTF). |
| [Tutorial: Send Slack message](<tutorial_send_slack_message_sql_udf.md>) | Build a user-defined operator that sends a Slack message, using SQL in a Unity Catalog (UDF). |
| [Tutorial: All UI widgets demo](<tutorial_all_ui_widgets/_index.md>) | Build a user-defined operator that uses all available UI widgets, using Python in a Unity Catalog (UDF). |
| [Tutorial: Gmail email sender operator](<tutorial_gmail_email_sender/_index.md>) | Build a user-defined operator that sends Gmail, using Python in a standalone `python-run-function`. |
