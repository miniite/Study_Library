---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/delta_lake/07_Phase_6_outcomes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 6: Design Delta Lake architecture - Phase 6 outcomes

[← Delta Lake architecture recommendations](<06_Delta_Lake_architecture_recommenda.md>) · [overview ↑](<_index.md>) · section 7/7 of [Phase 6: Design Delta Lake architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Design Delta Lake storage architecture, medallion architecture patterns, and data governance strategies for your Azure Databricks lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After completing Phase 6, you should have:

- Medallion architecture designed (bronze, silver, gold layers with clear purposes).
- Data ingestion strategy defined (batch, streaming, or CDC based on requirements).
- Table management strategy designed (managed vs external tables).
- Hub-and-spoke medallion architecture evaluated (for multi-domain organizations).
- Data quality strategy defined with appropriate checks at each layer.
- Data governance policies established (for example, catalog, lineage, discovery).
- Landing zone architecture designed (if required for external systems).
- Data product publishing model defined (centralized, distributed, or hybrid).

**Next phase**: [Phase 7: Plan Infrastructure as Code approach](<../iac/_index.md>)

**Implementation guidance**: For step-by-step instructions to implement your Delta Lake design, see [What is Delta Lake in Azure Databricks?](<../../21_Tables/delta/_index.md>).
