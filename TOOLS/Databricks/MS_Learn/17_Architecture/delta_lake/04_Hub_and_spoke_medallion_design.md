---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/delta_lake/04_Hub_and_spoke_medallion_design"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 6: Design Delta Lake architecture - Hub-and-spoke medallion design

[← Design table management strategy](<03_Design_table_management_strategy.md>) · [Design data governance strategy →](<05_Design_data_governance_strategy.md>) · section 4/7 of [Phase 6: Design Delta Lake architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Design Delta Lake storage architecture, medallion architecture patterns, and data governance strategies for your Azure Databricks lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The hub-and-spoke design pattern can be combined with medallion architecture for enterprise deployments. This pattern centralizes shared data assets while allowing domain-specific data processing.

**Hub-and-spoke medallion characteristics**

- **Data hub**: Ingests, curates, and manages organization-wide assets (for example, SAP data or general assets such as weather or financials). These can be considered source-linked data products.
- **Data domains**: Each domain reads some of the hub-curated data products and also ingests and curates its own domain-specific raw data. Domains then produce domain-specific data products.
- **Publishing models**
  - **Centralized publishing**: Domains publish data products back to the hub for organization-wide consumption.
  - **Distributed publishing**: Domains publish data products within their own catalogs for domain-specific use.

**Example hub-and-spoke medallion**

```
Data Hub (Central)
├── Bronze: Organization-wide raw data (SAP, financials, weather)
├── Silver: Curated shared datasets
└── Gold: Enterprise-wide data products

Sales Domain
├── Bronze: Sales-specific raw data + shared hub data
├── Silver: Sales analytics datasets
└── Gold: Sales data products (published to hub or domain)

Engineering Domain
├── Bronze: Engineering telemetry + shared hub data
├── Silver: Engineering metrics
└── Gold: Engineering dashboards (published within domain)
```

**Best practices for hub-and-spoke medallion**

- Use the hub for organization-wide shared data that multiple domains consume.
- Allow domains to ingest and curate their own domain-specific data.
- Establish clear data product publishing policies (centralized vs distributed).
- Use Unity Catalog catalogs to separate hub and domain data.
- Use Azure Databricks-managed OpenSharing to share data products between hub and domains.
