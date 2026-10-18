---
id: "TOOLS/Databricks/MS_Learn/25_Administration/admin_concepts/02_Databricks_admin_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks administration overview - Databricks admin types

[← Required Azure admin permissions](<01_Required_Azure_admin_permissions.md>) · [What are account admins? →](<03_What_are_account_admins.md>) · section 2/6 of [Databricks administration overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Core concepts and foundational information about Databricks administration privileges, responsibilities, and admin types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts](https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two main levels of admin privileges available on the Azure Databricks platform:

- [Account admins](#account-admins): Manage the Azure Databricks account, including enabling Unity Catalog, user provisioning, and account-level identity management.

- [Workspace admins](#workspace-admins): Manage workspace identities, access control, settings, and features for individual workspaces in the account.

Additionally, users can be assigned these feature-specific admin roles, which have narrower sets of privileges:

- [Marketplace admins](<../../10_Data_sharing/become_provider/_index.md>): Manage their account's Databricks Marketplace provider profile, including creating and managing Marketplace listings.
- [Metastore admins](<../../27_Unity_Catalog/admin_privileges/04_Metastore_admins.md#metastore-admins>): Manage privileges and ownership for all securable objects within a Unity Catalog metastore, such as who can create catalogs or query a table.

- [Billing admins](<../budget_policies.md>): View budgets and manage the serverless usage policies across account.
