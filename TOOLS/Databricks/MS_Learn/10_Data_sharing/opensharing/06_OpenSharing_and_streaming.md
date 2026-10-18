---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/opensharing/06_OpenSharing_and_streaming"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is OpenSharing? - OpenSharing and streaming

[← How do recipients access the shared data?](<05_How_do_recipients_access_the_share.md>) · [Delta Lake feature support matrix →](<07_Delta_Lake_feature_support_matrix.md>) · section 6/9 of [What is OpenSharing?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - OpenSharing is Databricks' open protocol for securely sharing data and AI assets with users outside your organization, whether or not they use Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/](https://learn.microsoft.com/en-us/azure/databricks/opensharing/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

OpenSharing supports Apache Spark Structured Streaming. A provider can share a table with history or a streaming table so that a recipient can use it as a Structured Streaming source, processing shared data incrementally with low latency. Recipients can also perform [Delta Lake time travel queries](<../../21_Tables/history/_index.md>) on tables shared with history.

To learn how to share tables with history, see [Add tables to a share](<../create_share/_index.md>). To learn how to use shared tables as streaming sources, see [Query a table using Apache Spark Structured Streaming](<../read_data_databricks/_index.md>) (for recipients of Databricks-to-Databricks sharing) or [Access a shared table using Spark Structured Streaming](<../read_data_open/_index.md>) (for recipients of Databricks-to-Open sharing data).

To learn how to share streaming tables, see [Add streaming tables to a share](<../create_share/_index.md>).

See also [Structured Streaming concepts](<../../22_Apache_Spark/concepts.md>).
