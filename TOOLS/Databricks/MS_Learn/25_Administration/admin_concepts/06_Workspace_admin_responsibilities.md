---
id: "TOOLS/Databricks/MS_Learn/25_Administration/admin_concepts/06_Workspace_admin_responsibilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks administration overview - Workspace admin responsibilities

[← What are workspace admins?](<05_What_are_workspace_admins.md>) · [overview ↑](<_index.md>) · section 6/6 of [Databricks administration overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Core concepts and foundational information about Databricks administration privileges, responsibilities, and admin types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts](https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As a workspace admin, your responsibilities include:

- [Managing identities in your workspace](#workspace-identities)
- [Creating and managing compute resources](#compute)
- [Managing workspace features and settings](#settings)

### Manage identities in your workspace

If your workspace is enabled for [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>), identities should be added at the account level. Workspace admins can then assign users, groups, and service principals to their workspace. For more information on adding and removing identities in a workspace, see [Manage users, service principals, and groups](<../users_groups/_index.md>).

Note

Databricks Academy has a [free course on Identity Administration](https://customer-academy.databricks.com/learn/course/1231/play/7430/course-introduction;lp=207). Before you can access the course, you first need to [register for Databricks Academy](https://customer-academy.databricks.com/learn/register) if you haven't already.

### Create and manage compute resources

Workspace admins can create SQL warehouses (a compute resource that lets you run SQL commands on data objects within Databricks SQL) and clusters for their workspace users. For instructions on creating SQL warehouses, see [Create a SQL warehouse](<../../18_Compute/create/_index.md>).

It is also the workspace admin's job to regulate how compute resources are used in their workspace. Workspace admins have the following tools:

- Limit workspace users' cluster creation options with [cluster policies](<../policies/_index.md>).
  - Databricks recommends managing all init scripts as cluster-scoped init scripts. Instead of using [global init scripts](<../../18_Compute/global.md>), manage init scipts using cluster policies.
- Learn which compute resources have [Unity Catalog access](<../../18_Compute/configure/_index.md>).

Note

Databricks Academy has a [free course on Compute Resources Administration](https://customer-academy.databricks.com/learn/course/1233/play/7441/course-introduction;lp=207).

### Manage workspaces features and settings

Workspace admins are responsible for managing select workspace behavior and settings. For information on other available workspace settings, see [Managing workspace settings](<../workspace_settings.md>).

Note

Databricks Academy has a [free course on Databricks Workspace Administration and Security](https://customer-academy.databricks.com/learn/course/1232/databricks-workspace-administration-and-security;lp=207).

## Additional resources

Databricks Academy has a [free self-paced learning path for platform administrators](https://customer-academy.databricks.com/learn/lp/207/platform-administrator-learning-plan). Before you can access the course, you first need to [register for Databricks Academy](https://customer-academy.databricks.com/learn/register) if you haven't already.

You can also sign up to attend a [live platform administration training](https://files.training.databricks.com/static/ilt-sessions/onboarding/index.html?utm_source=databricks&utm_medium=web&utm_campaign=7018y0000010b3oqaa&_ga=2.115610374.107910741.1678852231-1960333334.1675274743).

You can also get answers to many questions in the [Databricks Community](https://community.databricks.com).
