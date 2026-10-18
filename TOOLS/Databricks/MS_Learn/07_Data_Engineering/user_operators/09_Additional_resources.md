---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators/09_Additional_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer - Additional resources

[← Troubleshooting](<08_Troubleshooting.md>) · [overview ↑](<_index.md>) · section 9/9 of [User-defined operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Explore the following tutorials:

| Example | Type | Description |
| --- | --- | --- |
| [Gmail email sender](<../tutorial_gmail_email_sender/_index.md>) | `python-run-function` | Send DataFrame data as a CSV email attachment via Gmail. |
| [Compound interest calculator](<../tutorial_compound_interest_udf.md>) | `uc-udf` | Calculate future investment values using the compound interest formula. |
| [K-means clustering](<../tutorial_kmeans_clustering_udtf/_index.md>) | `uc-udtf` | Segment data into clusters using scikit-learn. |
| [Send Slack message](<../tutorial_send_slack_message_sql_udf.md>) | `uc-udf` | Send notifications to Slack channels via API. |
| [All UI widgets](<../tutorial_all_ui_widgets/_index.md>) | `uc-udf` | Reference operator showcasing all available UI widgets. |

For a complete reference to the YAML schema, see [User-defined operator YAML reference](<../operators_yaml_ref/_index.md>).
