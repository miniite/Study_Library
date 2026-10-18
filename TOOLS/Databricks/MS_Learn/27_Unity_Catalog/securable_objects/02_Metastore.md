---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/02_Metastore"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Metastore

[← The Unity Catalog object hierarchy](<01_The_Unity_Catalog_object_hierarchy.md>) · [Catalog →](<03_Catalog.md>) · section 2/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **metastore** is the top-level securable object in Unity Catalog. A metastore contains all securable objects registered in Unity Catalog in a single cloud region. These objects include not only the catalogs that organize your data, but also objects that control how data is accessed and shared, such as service credentials, storage credentials, external locations, connections, shares, recipients, providers, and clean rooms.

The following table summarizes important details about the metastore:

| Detail | Description |
| --- | --- |
| Scope | A metastore is scoped to a single cloud region. Your organization requires one metastore per region in which it operates. A single metastore can be attached to multiple workspaces in the same region. Permission grants in a metastore apply to all workspaces attached to that metastore. In other words, a privilege granted in one workspace is effective in all other workspaces sharing that metastore. |
| Metastore privileges | Privileges on the metastore allow operations at the metastore level. For example, `CREATE CATALOG` allows a user to create a catalog within the metastore. However, this doesn't grant the user access to data within the catalog. For the complete list of applicable privileges, see the [privilege types table](<../privileges_reference/_index.md>). Importantly, privileges granted at the metastore level do not inherit to child objects in the hierarchy. Metastore-level grants are scoped to metastore-level operations only. This differs from the privilege inheritance behavior for catalog and schema grants, where inherited privileges automatically apply to all current and future child objects. See [Privilege inheritance](<../permissions_concepts/_index.md>). |
| Metastore admins | The metastore admin is an optional role in Azure Databricks. It is assigned by account admins. Certain capabilities are available only to metastore admins, including deleting the metastore, managing workspace assignments, and taking ownership of any object in the metastore, which gives indirect access to all data in the metastore. These capabilities cannot be granted through standard privilege grants. See [Metastore admins](<../admin_privileges/04_Metastore_admins.md#metastore-admins>). When a workspace is enabled for Unity Catalog automatically, workspace admins receive a default set of metastore-level privileges, including `CREATE CATALOG`, `CREATE STORAGE CREDENTIAL`, and `CREATE EXTERNAL LOCATION`. These do not transfer to other workspaces attached to the same metastore. See [Workspace admin privileges when workspaces are enabled for Unity Catalog automatically](<../admin_privileges/_index.md>). |
