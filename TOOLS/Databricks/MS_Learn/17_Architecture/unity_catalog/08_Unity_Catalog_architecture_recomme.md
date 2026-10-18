---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog/08_Unity_Catalog_architecture_recomme"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture - Unity Catalog architecture recommendations

[← Hub-and-spoke design pattern](<07_Hub_and_spoke_design_pattern.md>) · [Phase 3 outcomes →](<09_Phase_3_outcomes.md>) · section 8/9 of [Phase 3: Design Unity Catalog architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Recommended**

- Segregate SDLC environments in Unity Catalog metastore on the catalog level of the 3-level namespace.
- Use the isolation levels of Unity Catalog to segregate workloads, teams, and business units.
- Use Azure Databricks-managed OpenSharing to share tables across clouds and regions.
- For cross-region setups, evaluate the frequency and volume of data access across cloud regions. If the cost gets too high, consider setting up a pipeline to synchronize tables between regions.
- Use Unity Catalog managed tables and do not provide storage-level access to buckets.
- Use volumes for Unity Catalog-secured Portable Operating System Interface (POSIX)-style file paths.
- Avoid legacy data access patterns such as mounting cloud storage and instance profiles wherever possible.
- Evaluate whether customer-managed encryption keys (for both managed services and storage) are needed for increased control over data at rest.

**Avoid**

- Do not use access modes other than standard or dedicated for Unity Catalog-enabled workspaces.
- Do not store production data on DBFS (Databricks File System).
- Do not register external tables across regions (metastores).
- Do not use the root bucket (DBFS) for storage of customer data. Make sure to understand the risks and workarounds for the root bucket.
