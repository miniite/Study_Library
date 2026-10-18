---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/access_control"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access control in Unity Catalog

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how access control works in Unity Catalog, including privileges, ABAC policies, object ownership, and data-level restrictions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Access control in Unity Catalog is built on the following complementary models:

- **Privileges and ownership** control *who* can access *what*, using grants on securable objects.
- **Attribute-based policies (ABAC)** control *what* data users can access, using governed tags and centralized policies.
- **Table-level filtering and masking** control *what* data users can see within tables using table-specific filters and views.
- **Workspace-level restrictions** control *where* users can access data, by limiting objects to specific workspaces.

These models work together to enforce secure, fine-grained access across your data environment.

## When to use each access control mechanism

Workspace bindings, privileges, and ABAC policies all evaluate access at different levels, and they are designed to be used together. The following table compares them across common access control criteria:

Note

Databricks recommends using attribute-based access control (ABAC) to centralize and scale access control based on governed tags. Use row filters and column masks only when you need per-table logic or haven't adopted ABAC yet.

| Mechanism | Applies to | Defined using | Use case |
| --- | --- | --- | --- |
| [Privileges](<manage_privileges/_index.md>) | Catalogs, schemas, tables | Grants (`GRANT`, `REVOKE`), ownership | Baseline access and delegation |
| [ABAC policies](<abac.md>) | Tagged objects (tables, schemas) | Policies with governed tags and UDFs | Centralized, tag-driven policies and dynamic enforcement |
| [Table-level row/column filters](<filters_and_masks/_index.md>) | Individual tables | UDFs on the table itself | Table-specific filtering or masking |
| [Workspace bindings](<workspace_catalog_binding.md>) | Catalogs, external locations, storage credentials | Workspace assignment | Restricting access to objects from specific workspaces |

## Permissions model

| Topic | Description |
| --- | --- |
| [Permissions concepts](<permissions_concepts/_index.md>) | Understand the Unity Catalog object hierarchy, privilege inheritance, and how access flows from parent to child objects. |
| [Privileges reference](<privileges_reference/_index.md>) | View detailed descriptions of every privilege in Unity Catalog. |
| [Admin roles](<admin_privileges/_index.md>) | Learn about account admin, workspace admin, and metastore admin roles and their scopes. |

## Manage access

| Topic | Description |
| --- | --- |
| [Manage privileges](<manage_privileges/_index.md>) | Grant, revoke, and inspect privileges on Unity Catalog objects using Catalog Explorer and SQL. |
| [Access requests](<access_requests.md>) | Let users request privileges on Unity Catalog objects, route requests to reviewers or third-party tools, and track request history. |
| [Workspace-catalog binding](<workspace_catalog_binding.md>) | Restrict which workspaces can access specific catalogs, external locations, and storage credentials. |

## Fine-grained data access

| Topic | Description |
| --- | --- |
| [Attribute-based access control (ABAC)](<abac.md>) | Define centralized, tag-driven policies that dynamically filter and mask data across your catalog. |
| [Row filters and column masks](<filters_and_masks/_index.md>) | Apply per-table row and column filters using UDFs to control what data users see at query time. |
