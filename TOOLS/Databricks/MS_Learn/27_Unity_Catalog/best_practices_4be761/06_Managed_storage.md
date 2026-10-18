---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/06_Managed_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Managed storage

[← Catalogs and schemas](<05_Catalogs_and_schemas.md>) · [Managed and external tables →](<07_Managed_and_external_tables.md>) · section 6/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed tables and volumes, objects whose lifecycle is fully managed by Unity Catalog, are stored in default storage locations, known as *managed storage*. You can set up managed storage at the metastore, catalog, or schema level. Data is stored at the lowest available location in the hierarchy. For details, see [Specify a managed storage location in Unity Catalog](<../../06_Data_guides/managed_storage.md>).

Best practices for managed storage locations:

- Give preference to catalog-level storage as your primary unit of data isolation.

  Metastore-level storage was required in early Unity Catalog environments but is no longer required.
- If you choose to create a metastore-level managed location, use a dedicated container.
- Do not use a container that can be accessed from outside of Unity Catalog.

  If an external service or principal accesses data in the managed storage location, bypassing Unity Catalog, access control and auditability on managed tables and volumes are compromised.
- Do not reuse a container that is or was used for your [DBFS root file system](<../../06_Data_guides/dbfs.md>).

- If you have storage-intensive workloads, don't use a single storage account and container for managed storage and other external locations.

  re:[ADLS] accounts support 20,000 requests per second by default. This can cause workload throttling and slowdown. Using multiple containers in the same storage account doesn't change this account-wide limit. You should therefore stripe storage across multiple storage accounts.

  Such striping would be invisible to Unity Catalog end-users.
