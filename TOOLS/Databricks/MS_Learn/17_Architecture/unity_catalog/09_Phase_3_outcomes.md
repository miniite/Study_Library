---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog/09_Phase_3_outcomes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture - Phase 3 outcomes

[← Unity Catalog architecture recommendations](<08_Unity_Catalog_architecture_recomme.md>) · [overview ↑](<_index.md>) · section 9/9 of [Phase 3: Design Unity Catalog architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After completing Phase 3, you should have:

- Governance model selected based on organizational structure (centralized, decentralized, federated, or hybrid).
- Metastore architecture designed (typically one per region).
- Unity Catalog storage architecture designed (managed vs external vs foreign objects).
- Catalog structure defined using environment-based, domain-based, or hybrid patterns.
- Storage credential strategy designed with separate credentials for different environments or domains.
- External location strategy designed for existing cloud storage that requires Unity Catalog governance.
- Permission model designed with clear roles (for example, curators, consumers, engineers, analysts).
- Hub-and-spoke design evaluated for enterprise deployments with shared and domain-specific data.

**Next phase**: [Phase 4: Design network architecture](<../network/_index.md>)

**Implementation guidance**: For step-by-step instructions to implement your Unity Catalog design, see [What is Unity Catalog?](<../../27_Unity_Catalog/unity_catalog.md>).
