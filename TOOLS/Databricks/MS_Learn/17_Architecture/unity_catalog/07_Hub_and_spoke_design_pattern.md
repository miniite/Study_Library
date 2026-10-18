---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog/07_Hub_and_spoke_design_pattern"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture - Hub-and-spoke design pattern

[← Design permission model](<06_Design_permission_model.md>) · [Unity Catalog architecture recommendations →](<08_Unity_Catalog_architecture_recomme.md>) · section 7/9 of [Phase 3: Design Unity Catalog architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The hub-and-spoke design pattern is a common architecture for enterprise Unity Catalog deployments. This pattern centralizes shared data assets in a hub catalog while allowing domain-specific data in spoke catalogs.

**Hub-and-spoke characteristics**

- **Hub catalog**: Contains organization-wide shared data assets (for example, customer master data, reference data, centrally curated datasets).
- **Spoke catalogs**: Contain domain-specific data owned and managed by business units (for example, sales analytics, marketing campaigns).
- **Storage separation**: Hub and domain catalogs use dedicated storage with separate storage credentials.
- **Managed tables preference**: For structured data in the lakehouse, use managed tables.
- **Volumes for raw data**: Use volumes to access landing, raw, or unstructured data (which can sit outside the lakehouse because third parties usually require access to these storage locations directly).
- **External tables for sharing**: Use external tables to share data outside of the lakehouse (to other systems not able to use OpenSharing or that need direct access to the storage location).

**Example hub-and-spoke design**

```
Metastore (region: us-east-1)
├── Hub Catalog (prod_hub)
│   ├── Storage credential: hub-prod-credential
│   ├── External location: s3://company-hub-prod/
│   └── Schemas: customers, products, reference_data
│
├── Sales Domain Catalog (sales_prod)
│   ├── Storage credential: sales-prod-credential
│   ├── External location: s3://company-sales-prod/
│   └── Schemas: transactions, forecasts, reports
│
└── Engineering Domain Catalog (engineering_prod)
    ├── Storage credential: engineering-prod-credential
    ├── External location: s3://company-engineering-prod/
    └── Schemas: telemetry, monitoring, logs
```

**Best practices for hub-and-spoke design**

- Use the hub catalog for organization-wide shared data that multiple domains consume.
- Use spoke catalogs for domain-specific data owned by business units.
- Separate storage credentials and external locations for hub and each spoke.
- Use Azure Databricks-managed OpenSharing to share data from hub to spokes.
- Document data ownership and lineage for hub and spoke catalogs.
- Note: The metastore storage is now optional and recommended not to be used.
