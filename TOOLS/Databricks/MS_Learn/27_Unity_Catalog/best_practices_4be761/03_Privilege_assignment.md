---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/03_Privilege_assignment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Privilege assignment

[← Admin roles and powerful privileges](<02_Admin_roles_and_powerful_privilege.md>) · [Metastores →](<04_Metastores.md>) · section 3/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Securable objects in Unity Catalog are hierarchical, and privileges are inherited downward. Use this inheritance hierarchy to develop an effective privilege model.

Best practices:

- Understand the role of the `USE CATALOG` and `USE SCHEMA` privileges:

  - `USE CATALOG | SCHEMA` grants the ability to view data in the catalog or schema. Alone, these privileges do not grant `SELECT` or `READ` on the objects inside the catalog or schema, but they are a prerequisite to granting users that access. Grant these privileges only to users who should be able to view data in the catalog or schema.
  - `USE CATALOG | SCHEMA`, by restricting access to a catalog or schema, prevents object owners (for example, a table creator) from inadvertently assigning access to that object (table) to users who shouldn't have access. It is typical to create a schema per team and grant `USE SCHEMA` and `CREATE TABLE` only to that team (along with `USE CATALOG` on the parent catalog).
- Understand the role of the `BROWSE` privilege:

  - `BROWSE` allows users to view metadata for objects in a catalog using Catalog Explorer, the schema browser, search, the lineage graph, `information_schema`, and the REST API. It does not grant access to data.
  - `BROWSE` enables users to discover data and request access to it, even if they do not have the `USE CATALOG` or `USE SCHEMA` privileges.
  - Databricks recommends granting `BROWSE` on catalogs to the `All account users` group at the catalog level to make data discoverable and support access requests.
- Configure access request destinations to support self-service access:

  - When access request destinations are not configured, users cannot request access to objects, even if they can discover them.
  - Databricks recommends enabling default email destinations so requests are automatically sent to the catalog owner or object owner when no other destination is configured.
  - Destination can be configured to email addresses, Slack, Microsoft Teams, PagerDuty, webhooks, or a redirect URL to your organization's request system.
- Understand the difference between object ownership and the `MANAGE` privilege:

  - An object's owner has all privileges on the object, such as `SELECT` and `MODIFY` on a table, as well as permission to grant privileges on the securable object to other principals and to transfer ownership to other principals.
  - Owners can grant the `MANAGE` privilege to delegate ownership abilities on an object to other principals.
  - Catalog and schema owners can transfer ownership of any object in the catalog or schema.
  - It is best to configure ownership or grant the `MANAGE` privilege on all objects to a group that is responsible for administration of grants on the object.
- Use group ownership to enable collaborative editing of views and metric views:

  - By default, only the owner of a view or metric view can edit its definition. This prevents privilege escalation where an editor could modify the view to access unauthorized data.
  - To enable multiple users to safely edit the same view or metric view, transfer ownership to a group and grant that group access to the source tables. All group members can then edit the definition, and data access is limited to what the group has permission to see.
  - For detailed guidance, see [Enable collaborative editing](<../manage.md#collaborative-editing>).
- Reserve direct `MODIFY` access to production tables for service principals.

For more information, see [Manage privileges in Unity Catalog](<../manage_privileges/_index.md>).
