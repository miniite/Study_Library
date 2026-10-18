---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/hive_metastore/02_Access_control_in_Unity_Catalog_co"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with the legacy Hive metastore alongside Unity Catalog - Access control in Unity Catalog compared to the legacy Hive metastore

[← Query the legacy Hive metastore in Unity Catalog](<01_Query_the_legacy_Hive_metastore_in.md>) · [Joins between Unity Catalog and Hive metastore objects →](<03_Joins_between_Unity_Catalog_and_Hi.md>) · section 2/5 of [Work with the legacy Hive metastore alongside Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to work with the Azure Databricks workspace-level Hive metastore alongside the Unity Catalog metastore without using Hive metastore federation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you configured [legacy table access control](<../table_acls.md>) on the Hive metastore, Databricks continues to enforce those access controls for data in the `hive_metastore` catalog for clusters running in the standard access mode.

The Unity Catalog access model differs slightly from legacy access controls:

- **Metastore**: The Unity Catalog is an account-level object, and the Hive metastore is a workspace-level object. Permissions defined within the `hive_metastore` catalog always refer to the local users and groups in the workspace.
- **Account groups**: Access control policies in Unity Catalog are applied to account groups, while access control policies for the Hive metastore are applied to workspace-local groups. See [Group sources](<../../25_Administration/groups.md#sources>).
- **`USE CATALOG` and `USE SCHEMA` permissions are required on the catalog and schema for all operations on objects inside the catalog or schema**: Regardless of a principal's privileges on a table, the principal must also have the `USE CATALOG` privilege on its parent catalog to access the schema and the `USE SCHEMA` privilege to access objects within the schema. With workspace-level table access controls, on the other hand, granting `USAGE` on the root catalog automatically grants `USAGE` on all databases, but `USAGE` on the root catalog is not required.
- **Views**: In Unity Catalog, the owner of a view does not need to be an owner of the view's referenced tables and views. Having the `SELECT` privilege is sufficient, along with `USE SCHEMA` on the views' parent schema and `USE CATALOG` on the parent catalog. With workspace-level table access controls, a view's owner needs to be an owner of all referenced tables and views.
- **No support for `ANY FILE` or `ANONYMOUS FUNCTION`**: In Unity Catalog, there is no concept of an `ANY FILE` or `ANONYMOUS FUNCTION` securable that might allow an unprivileged user to run privileged code.
- **No support for `DENY`**: The Unity Catalog privilege model is built on the principle of least privilege. Privileges that are not granted are implicitly denied.
- **No `READ_METADATA` privilege**: Unity Catalog manages access to view metadata in a different way. See [Unity Catalog privileges reference](<../privileges_reference/_index.md>).
