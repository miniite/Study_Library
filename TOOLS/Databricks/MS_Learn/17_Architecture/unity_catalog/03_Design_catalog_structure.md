---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog/03_Design_catalog_structure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture - Design catalog structure

[← Design metastore architecture](<02_Design_metastore_architecture.md>) · [Design storage credential strategy →](<04_Design_storage_credential_strategy.md>) · section 3/9 of [Phase 3: Design Unity Catalog architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Catalogs are the first organizational layer within a metastore. They contain schemas, which contain tables, views, volumes, and functions. Your catalog design determines how data assets are organized and accessed.

### Catalog design patterns

**Environment-based catalogs**

Separate catalogs for software development lifecycle (SDLC) environments such as development, staging, and production (for example, `dev`, `staging`, `prod`). This pattern supports environment promotion workflows and prevents accidental production changes.

Isolate the environments at the catalog level of the 3-level namespace that Unity Catalog provides:

- `dev` catalog covers development data locations.
- `prod` catalog covers production data locations.
- Catalogs can be combinations of SDLC and business or organizational unit names, for example: `sales_dev`, `sales_prod`, `engineering_dev`

**Domain-based catalogs**

Separate catalogs for business domains or organizational units (for example, `sales`, `marketing`, `finance`, `engineering`). This pattern aligns with data mesh architectures and domain ownership.

**Hybrid catalogs**

Combines environment and domain patterns (for example, `sales_prod`, `sales_dev`, `finance_prod`, `finance_dev`). This provides both isolation and clear ownership.

**Data lifecycle catalogs**

Separate catalogs for different data maturity stages (for example, `raw`, `curated`, `analytics`). This pattern follows medallion architecture principles at the catalog level.

### Sandbox and development areas

Many teams need sandbox areas to create temporary datasets for internal use. Provide individuals or teams their own sandboxed schemas where they can add tables, but cannot share with anyone outside their team since they do not own the containing schema and catalog.

### Catalog naming conventions

Choose a naming convention for your catalogs that aligns with certain configurations, for example, by software development lifecycle environment (Dev, Test, Prod), medallion layer (Bronze, Silver, Gold), or business unit (Billing, Customer, Sales). The exact naming conventions should be defined by your architecture team.

**Best practices for catalog design**

- Use environment-based catalogs as the default for most organizations.
- Use domain-based catalogs for data mesh or federated governance models.
- Limit the number of catalogs to reduce administrative overhead (typically 3-10 per metastore).
- Use consistent naming conventions across all catalogs.
- Document catalog purposes and data ownership in catalog comments.
- Use catalog grants to control who can create schemas and tables within each catalog.
- Avoid creating separate catalogs for individual teams or projects (use schemas instead).
