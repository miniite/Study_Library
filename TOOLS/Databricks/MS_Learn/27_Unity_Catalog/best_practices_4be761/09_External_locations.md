---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/09_External_locations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - External locations

[← Managed and external volumes](<08_Managed_and_external_volumes.md>) · [Cross-region and cross-platform sharing →](<10_Cross_region_and_cross_platform_sh.md>) · section 9/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

External location securable objects, by combining storage credentials and storage paths, provide strong control and auditability of storage access. It is important to prevent users from accessing the containers registered as external locations directly, bypassing the access control provided by Unity Catalog.

To use external locations effectively:

- Ensure that you limit the number of users with direct access to any container that is being used as an external location.
- Do not mount storage accounts to DBFS if they are also being used as external locations. Databricks recommends that you migrate mounts on cloud storage locations to external locations in Unity Catalog using [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>).
- Grant the ability to create external locations only to administrators who are tasked with setting up connections between Unity Catalog and cloud storage, or to trusted data engineers.

  External locations provide access from within Unity Catalog to a broadly encompassing location in cloud storage, for example, an entire bucket or container (abfss://mycompany-[hr-prod@storage-account.dfs.core.windows.net](mailto:hr-prod@storage-account.dfs.core.windows.net)) or a broad subpath (abfss://mycompany-[hr-prod@storage-account.dfs.core.windows.net](mailto:hr-prod@storage-account.dfs.core.windows.net)/unity-catalog). The intention is that a cloud administrator can be involved in setting up a few external locations and then delegate the responsibility of managing those locations to an Azure Databricks administrator in your organization. The Azure Databricks administrator can then further organize the external location into areas with more granular permissions by registering external volumes or external tables at specific prefixes under the external location.

  Because external locations are so encompassing, Databricks recommends giving the `CREATE EXTERNAL LOCATION` permission only to an administrator who is tasked with setting up connections between Unity Catalog and cloud storage, or to trusted data engineers. To provide other users with more granular access, Databricks recommends registering external tables or volumes on top of external locations and granting users access to data using volumes or tables. Since tables and volumes are children of a catalog and schema, catalog or schema administrators have the ultimate control over access permissions.

  You can also control access to an external location by binding it to specific workspaces. See [Assign an external location to specific workspaces](<../../06_Data_guides/manage_external_locations/_index.md>).
- Don't grant general `READ FILES` or `WRITE FILES` permissions on external locations to end users.

  Users shouldn't use external locations for anything but creating tables, volumes, or managed locations. They should not use external locations for path-based access for data science or other non-tabular data use cases.

  For path-based access to non-tabular data, use volumes. Cloud URI access to data under the volume path is governed by the privileges granted on the volume, not the privileges granted on the external location where the volume is stored.

  Volumes let you work with files using SQL commands, dbutils, Spark APIs, REST APIs, Terraform, and a user interface for browsing, uploading, and downloading files. Moreover, volumes offer a FUSE mount that is accessible on the local file system under `/Volumes/<catalog_name>/<schema_name>/<volume_name>/`. The FUSE mount allows data scientists and ML engineers to access files as if they were in a local filesystem, as required by many machine learning or operating system libraries.

  If you must grant direct access to files in an external location (for exploring files in cloud storage before a user creates an external table or volume, for example), you can grant `READ FILES`. Use cases for granting `WRITE FILES` are rare.
- Avoid path overlap conflicts: never create external volumes or tables at the root of an external location.

  If you do create external volumes or tables at the external location root, you can't create any additional external volumes or tables on the external location. Instead, create external volumes or tables on a sub-directory inside the external location.
- Enable [file events](<../../06_Data_guides/manage_external_locations/_index.md>) for optimal file processing performance.

  When file events are enabled for an external location, Azure Databricks tracks ingestion metadata by processing change notifications from cloud providers. This improves the performance and reliability of downstream features, such as [file arrival triggers](<../../07_Data_Engineering/file_arrival_triggers/_index.md>) and [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).

You should use external locations only to do the following:

- Register external tables and volumes using the `CREATE EXTERNAL VOLUME` or `CREATE TABLE` commands.
- Register a location as managed storage. The `CREATE MANAGED STORAGE` privilege is a precondition.
- Explore existing files in cloud storage before you create an external table or volume at a specific prefix. The `READ FILES` privilege is a precondition. Assign this privilege sparingly. See the recommendation in the previous list for details.

### External locations vs. external volumes

Before volumes were released, some Unity Catalog implementations assigned `READ FILES` access directly to external locations for data exploration. With the availability of volumes that register files in any format, including structured, semi-structured, and unstructured data, there is no real reason to use external locations for anything but creating tables, volumes, or managed locations. For detailed information about when to use external locations and when to use volumes, see  [Managed and external volumes](#managed-external-volumes) and  [External locations](#external-loc).
