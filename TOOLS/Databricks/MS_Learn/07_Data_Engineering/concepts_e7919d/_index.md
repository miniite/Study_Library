---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/concepts_e7919d"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline concepts

**Learn page, split into 2 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakeflow pipelines are a declarative framework for batch and streaming pipelines in SQL and Python, with flows, streaming tables, materialized views, and sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow pipelines provide a declarative framework for building batch and streaming data pipelines in SQL and Python. Their core concepts are pipelines, flows, streaming tables, materialized views, and sinks, which work together to process data with automatic orchestration and incremental updates.

Lakeflow pipelines extend Apache Spark™ Declarative Pipelines (SDP). To learn more about SDP and how it compares with Lakeflow pipelines, see [Apache Spark Declarative Pipelines](<../spark_declarative_pipelines.md>).

Tip

New to pipelines? Start with [How to use Spark Declarative Pipelines on Lakeflow](<../how_to_use_pipelines.md>) to understand how you use pipelines across their lifecycle, and why, with links to the tasks at each stage.

Note

Lakeflow pipelines require the [Premium plan](https://databricks.com/product/pricing/platform-addons). Contact your Databricks account team for more information.

## Sections (read in order)

1. [What are the benefits of pipelines?](<01_What_are_the_benefits_of_pipelines.md>)
2. [Key concepts](<02_Key_concepts.md>)
