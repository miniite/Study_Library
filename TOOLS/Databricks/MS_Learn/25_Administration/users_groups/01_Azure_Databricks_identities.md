---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users_groups/01_Azure_Databricks_identities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users, service principals, and groups - Azure Databricks identities

[← overview](<_index.md>) · [Who can manage identities in Azure Databricks? →](<02_Who_can_manage_identities_in_Azure.md>) · section 1/4 of [Manage users, service principals, and groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to manage users, groups, and service principals in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks supports three types of identities for authentication and access control:

| Identity type | Description |
| --- | --- |
| [Users](<../users/_index.md>) | User identities recognized by Azure Databricks and represented by email addresses. |
| [Service principals](<../service_principals.md>) | Identities for use with jobs, automated tools, and systems such as scripts, apps, and CI/CD platforms. |
| [Groups](<../groups.md>) | A collection of identities used by admins to manage group access to workspaces, data, and other securable objects. All Databricks identities can be assigned as members of groups. |

A Azure Databricks account can have a maximum of 10,000 combined users and service principals, along with up to 5,000 groups.
Each workspace also can have a maximum of 10,000 combined users and service principals as members, along with up to 5,000 groups.

Azure Databricks can also store *identity attributes* (such as title, department, and cost center) sourced from your identity provider on account users, for use in access policies. Identity attributes are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Identity attributes](<../identity_attributes.md>).
