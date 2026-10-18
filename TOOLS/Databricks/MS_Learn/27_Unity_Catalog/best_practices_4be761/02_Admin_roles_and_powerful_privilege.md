---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/02_Admin_roles_and_powerful_privilege"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Admin roles and powerful privileges

[← Identities](<01_Identities.md>) · [Privilege assignment →](<03_Privilege_assignment.md>) · section 2/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Assigning admin roles and powerful privileges like `ALL PRIVILEGES` and `MANAGE` requires care:

- Understand the privileges of account admins, workspace admins, and metastore admins before you assign them. See [Admin privileges in Unity Catalog](<../admin_privileges/_index.md>).
- Assign these roles to groups whenever possible.
- Metastore admins are optional. Assign them only if you need them. For guidance, see [Metastore admins](<../admin_privileges/04_Metastore_admins.md#metastore-admins>).
- Assign object ownership to groups, especially if objects are used in production. The creator of any object is its first owner. Creators should reassign ownership to appropriate groups.
- Only metastore admins, owners, and users with the `MANAGE` privilege on an object can grant privileges on that object. Owners of parent catalogs and schemas also have the ability to grant privileges on all objects in the catalog or schema. Be sparing in your assignment of ownership and the `MANAGE` privilege.
- Be sparing in your assignment of `ALL PRIVILEGES`, which includes all privileges except `MANAGE`, `EXTERNAL USE LOCATION`, and `EXTERNAL USE SCHEMA`.
