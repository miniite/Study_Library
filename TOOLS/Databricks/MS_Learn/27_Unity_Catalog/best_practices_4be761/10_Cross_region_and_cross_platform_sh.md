---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/10_Cross_region_and_cross_platform_sh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Cross-region and cross-platform sharing

[← External locations](<09_External_locations.md>) · [Unity Catalog REST APIs →](<11_Unity_Catalog_REST_APIs.md>) · section 10/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can have only one metastore per region. If you want to share data between workspaces on different regions, use Databricks-to-Databricks [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>).

Best practices:

- Use your single-region metastore for all software development lifecycle scopes and business units, for example, dev, test, prod, sales, and marketing. Ensure that the workspaces that require frequent shared data access are located in the same region.
- Use Databricks-to-Databricks OpenSharing between cloud regions or cloud providers.
- Use OpenSharing for tables that are infrequently accessed, because you are responsible for egress charges from cloud region to cloud region. If you must share frequently accessed data across regions or cloud providers, see: [Monitor and manage OpenSharing egress costs (for providers)](<../../10_Data_sharing/manage_egress.md>).

Be aware of the following limitations when you use Databricks-to-Databricks sharing:

- Lineage graphs are created at the metastore level, and do not cross region or platform boundaries. This applies even if a resource is shared across metastores within the same Databricks account: lineage information from the source is not be visible in the destination, and vice versa.
- Access control is defined at the metastore level, and does not cross region or platform boundaries. If a resource has privileges assigned to it and that resource is shared to another metastore in the account, the privileges on that resource do not apply to the destination share. You must grant privileges on the destination share in the destination.

## Compute configurations

Databricks recommends using compute policies to limit the ability to configure clusters based on a set of rules. Compute policies let you limit users to creating Unity Catalog-enabled clusters, specifically clusters that use standard access mode (formerly shared access mode) or dedicated access mode (formerly single-user or assigned access mode).

Only clusters that use one of these access modes can access data in Unity Catalog. All serverless compute and DBSQL compute support Unity Catalog.

Databricks recommends standard access mode for all workloads. Use dedicated access mode only if your required functionality is not supported by standard access mode. See [Access modes](<../../18_Compute/configure/_index.md>).
