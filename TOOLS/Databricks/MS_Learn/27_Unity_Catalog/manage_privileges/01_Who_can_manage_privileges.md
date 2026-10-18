---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manage_privileges/01_Who_can_manage_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage privileges in Unity Catalog - Who can manage privileges?

[← overview](<_index.md>) · [Show, grant, and revoke privileges →](<02_Show_grant_and_revoke_privileges.md>) · section 1/3 of [Manage privileges in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Grant, revoke, and inspect privileges on Unity Catalog securable objects, and manage object ownership.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Initially, users have no access to data in a metastore. Azure Databricks account admins, workspace admins, and metastore admins have default privileges for managing Unity Catalog. See [Admin privileges in Unity Catalog](<../admin_privileges/_index.md>).

All securable objects in Unity Catalog have an owner. Object owners have all privileges on that object, including the ability to grant privileges to other principals. Owners can grant other users the `MANAGE` privilege on the object, which allows users to manage privileges on the object. See [Manage object ownership](#manage-ownership).

Privileges can be granted by any of the following:

- The owner of the object.
- The owner of the catalog or schema that contains the object.
- A user with the `MANAGE` privilege on the object.
- A metastore admin.

Account admins can also grant privileges directly on a metastore.

### Workspace catalog privileges

If your workspace was enabled for Unity Catalog automatically, the workspace is attached to a metastore by default and a workspace catalog is created for your workspace in the metastore. Workspace admins are the default owners of the workspace catalog. As owners, they can manage privileges on the workspace catalog and all child objects.

All workspace users receive the `USE CATALOG` privilege on the workspace catalog. Workspace users also receive the `USE SCHEMA`, `CREATE TABLE`, `CREATE VOLUME`, `CREATE MODEL`, `CREATE FUNCTION`, and `CREATE MATERIALIZED VIEW` privileges on the `default` schema in the catalog.

For more information, see [Get started with Unity Catalog](<../get_started.md>).
