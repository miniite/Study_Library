---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/delta_lake/06_Delta_Lake_architecture_recommenda"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 6: Design Delta Lake architecture - Delta Lake architecture recommendations

[← Design data governance strategy](<05_Design_data_governance_strategy.md>) · [Phase 6 outcomes →](<07_Phase_6_outcomes.md>) · section 6/7 of [Phase 6: Design Delta Lake architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Design Delta Lake storage architecture, medallion architecture patterns, and data governance strategies for your Azure Databricks lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Recommended**

- Use the medallion architecture to structure the data lake (bronze, silver, gold).
- Use Unity Catalog managed tables for all lakehouse data (bronze through gold).
- Use Unity Catalog volumes for landing zones and raw unstructured data.
- Implement data quality checks at each layer (bronze, silver, gold).
- Use Unity Catalog to enable data discovery and lineage tracking.
- Enable predictive optimization for frequently queried managed tables.
- Establish clear data product publishing policies for hub-and-spoke architectures.

**Avoid**

- Don't create data silos by duplicating operational data across domains.
- Don't use external tables unless data must remain in specific storage paths.
- Don't skip bronze layer (always preserve raw data as source of truth).
- Don't bypass data quality checks to meet delivery deadlines.
- Don't allow unmanaged data sprawl without Unity Catalog governance.
