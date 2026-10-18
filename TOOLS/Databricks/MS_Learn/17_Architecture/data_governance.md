---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/data_governance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data and AI governance

**Learn page** · `reference-architecture` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/)

<!-- explainer:start -->
> **From Microsoft Learn** - Data and AI governance principles for Azure Databricks: centrally manage data and AI assets, unify access control, and maintain data quality with Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The architectural principles of the **data and AI governance** pillar cover how to centrally manage assets and access.

![Data governance architecture diagram for Databricks.](<../_media/data_governance_639764_15aac7.png>)

## Principles of data and AI governance

1. **Unify data and AI management**

   Data and AI management is the foundation for executing the data and AI governance strategy. It involves the collection, integration, organization, and persistence of trusted data assets to help organizations maximize their value. A unified catalog centrally and consistently stores all your data and analytical artifacts, as well as the metadata associated with each data object. It enables end users to discover the data sets available to them and provides provenance visibility by tracking the lineage of all data assets.
2. **Unify data and AI security**

   There are two tenets of effective data security governance: understanding who has access to what data, and who has recently accessed what data assets. This information is critical for almost all compliance requirements for regulated industries and is fundamental to any security governance program. With a unified data security system, the permissions model can be centrally and consistently managed across all data assets. Data access is centrally audited with alerting and monitoring capabilities to promote accountability.
3. **Establish data quality standards**

   Data quality is fundamental to deriving accurate and meaningful insights from data. Data quality has many dimensions, including completeness, accuracy, validity, and consistency. It must be actively managed to improve the quality of the final data sets so that the data serves as reliable and trustworthy information for business users.

## Next: Best practices for data and AI governance

See [Best practices for data and AI governance](<best_practices/_index.md>).
