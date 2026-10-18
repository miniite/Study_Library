---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/medallion"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is the medallion lakehouse architecture?

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the medallion architecture to create a reliable and optimized data architecture and maximize the usability of data in a lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The medallion architecture describes a series of data layers that denote the quality of data stored in the lakehouse. Azure Databricks recommends taking a multi-layered approach to building a single source of truth for enterprise data products.

This architecture guarantees atomicity, consistency, isolation, and durability as data passes through multiple layers of validations and transformations before being stored in a layout optimized for efficient analytics. The terms [bronze](#bronze) (raw), [silver](#silver) (validated), and [gold](#gold) (enriched) describe the quality of the data in each of these layers.

## Sections (read in order)

1. [Medallion architecture as a data design pattern](<01_Medallion_architecture_as_a_data_d.md>)
2. [Example medallion architecture](<02_Example_medallion_architecture.md>)
3. [Ingest raw data to the bronze layer](<03_Ingest_raw_data_to_the_bronze_laye.md>)
4. [Validate and deduplicate data in the silver layer](<04_Validate_and_deduplicate_data_in_t.md>)
5. [Power analytics with the gold layer](<05_Power_analytics_with_the_gold_laye.md>)
