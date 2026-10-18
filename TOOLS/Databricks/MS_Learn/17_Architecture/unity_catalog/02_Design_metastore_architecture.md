---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog/02_Design_metastore_architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture - Design metastore architecture

[← Choose a governance operational model](<01_Choose_a_governance_operational_mo.md>) · [Design catalog structure →](<03_Design_catalog_structure.md>) · section 2/9 of [Phase 3: Design Unity Catalog architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Unity Catalog metastore is the top-level regional container for metadata and governance. Each metastore stores metadata for securable objects (for example, tables, views, volumes, external locations, shares) and the permissions that govern access to them. The metastore is hosted as a multi-tenant service in the Azure Databricks control plane.

Unity Catalog allows a single metastore per region and only allows you to use that metastore in its assigned region. Each workspace must be assigned to exactly one metastore.

### Metastore admin role

A metastore can optionally be configured with a metastore admin, depending on your governance model. This role is not set when using automatic enablement of Unity Catalog. The metastore admin role is required if you want to manage the storage of Unity Catalog objects at the metastore level, and it is convenient if you want to manage data centrally across multiple workspaces in a region.

- In a **centralized model**, assign a single metastore admin or designated group.
- In a **decentralized model**, manage permissions through automated deployment pipelines rather than delegating to individual administrators.

If you use a metastore admin, it is strongly recommended to assign the role to a designated group instead of a single user.

### Isolation mechanisms

To support enterprise-grade segregation for security or organizational reasons, Unity Catalog supports isolation on several levels:

- **Admin isolation (delegation of management)**: Data should be managed by designated people or teams, based on the purpose or ownership of that data.
- **Workspace binding**: Data should only be accessed in designated environments, based on the purpose of that data.
  - One catalog (or other Unity Catalog object) can be bound to multiple workspaces.
  - One workspace can be bound to multiple catalogs, credentials, and external locations of the same metastore.
- **Storage isolation**: Data should be physically separated in storage.
- **Unity Catalog access control**: Users should only gain access to data or metadata based on agreed access rules.

Use these isolation mechanisms to segregate workloads, teams, or business units in a single metastore per region.

### Metastore design patterns

**Single cloud, single region deployment**

For organizations operating in a single cloud region, deploy one metastore in that region. All workspaces in the region are assigned to this metastore.

![Single cloud, single region metastore deployment.](<../../_media/metastore_single_cloud_single_region_8c4_1b2d94.png>)

**Single cloud, multi-region deployment**

For organizations operating in multiple regions of the same cloud, deploy one metastore per region. Each workspace is assigned to the metastore in its region. Use Azure Databricks-managed (D2D) OpenSharing to share data between metastores across regions.

![Single cloud, multi-region metastore deployment.](<../../_media/metastore_single_cloud_multi_region_c47c_fe0912.png>)

**Multi-cloud, multi-region deployment**

For organizations operating across multiple cloud providers and regions, deploy one metastore per region in each cloud. Use Azure Databricks-managed (D2D) OpenSharing to share data between metastores across clouds and regions.

![Multi-cloud, multi-region metastore deployment.](<../../_media/metastore_multi_cloud_multi_region_fdbd6_86ad58.png>)

**Alternative patterns**

- **One metastore per business unit**: Appropriate when business units require complete isolation with no data sharing.
- **One metastore per environment**: Less common pattern where dev, staging, and production use separate metastores for strict environment isolation.

### Multi-region design considerations

If multiple regions use Azure Databricks, a single Unity Catalog metastore must be deployed in each region. Users can work with the metastore in the same region as the workspace they are logged in to. To access data defined in a metastore of another region, Azure Databricks-managed (D2D) OpenSharing is recommended.

Warning

Do not register shared tables as external tables in more than one metastore. The risk is that any changes to the schema, table properties, and comments that occur as a result of writes to metastore A will not register at all with metastore B. Tables in metastore B would have to be recreated to have the correct schema, and table properties and comments would be entirely disconnected. This can also cause consistency issues with the Delta Commit service. Use D2D OpenSharing for sharing data between metastores.

**Best practices for multi-region design**

- Deploy one metastore per region as the default pattern.
- Use Azure Databricks-managed OpenSharing to share tables across regions.
- Evaluate the frequency and volume of data access across cloud regions. If the cost gets too high, consider setting up a pipeline to synchronize tables between regions.
- For cross-region setups, store metastore root storage in the same region as the metastore for performance.

**Best practices for metastore design**

- Use one metastore per region as the default pattern for operational simplicity.
- Assign workspaces in the same region to the same metastore.
- Use catalogs within a metastore to separate data by environment or domain.
- Create an administrative workspace per region for managing Unity Catalog resources.
- Document metastore assignments and regional boundaries in your runbook.

For new accounts created after November 9, 2023, metastores are automatically created and assigned.

For detailed information about Unity Catalog storage architecture including managed, external, and foreign objects, see [Phase 4: Design storage architecture](<../storage/_index.md>).
