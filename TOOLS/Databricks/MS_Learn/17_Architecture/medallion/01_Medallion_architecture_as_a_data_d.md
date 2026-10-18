---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/medallion/01_Medallion_architecture_as_a_data_d"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is the medallion lakehouse architecture? - Medallion architecture as a data design pattern

[← overview](<_index.md>) · [Example medallion architecture →](<02_Example_medallion_architecture.md>) · section 1/5 of [What is the medallion lakehouse architecture?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use the medallion architecture to create a reliable and optimized data architecture and maximize the usability of data in a lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A medallion architecture is a data design pattern used to organize data logically. Its goal is to incrementally and progressively improve the structure and quality of data as it flows through each layer of the architecture (from Bronze ⇒ Silver ⇒ Gold layer tables). Medallion architectures are sometimes also referred to as *multi-hop architectures*.

By progressing data through these layers, organizations can incrementally improve data quality and reliability, making it more suitable for business intelligence and machine learning applications.

Following the medallion architecture is a recommended best practice but not a requirement.

| Question | Bronze | Silver | Gold |
| --- | --- | --- | --- |
| What happens in this layer? | Raw data ingestion | Data cleaning and validation | Dimensional modeling and aggregation |
| Who is the intended user? | - Data engineers - Data operations - Compliance and audit teams | - Data engineers - Data analysts (use the Silver layer for a more refined dataset that still retains detailed information necessary for in-depth analysis) - Data scientists (build models and perform advanced analytics) | - Business analysts and BI developers - Data scientists and machine learning (ML) engineers - Executives and decision makers - Operational teams |
