---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_roles/01_Role_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage roles - Role overview

[← overview](<_index.md>) · [Create a role →](<02_Create_a_role.md>) · section 1/4 of [Manage roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Create, manage, and configure database Postgres roles in Lakebase Postgres projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a project, a Postgres role is automatically created for your Databricks identity (for example, `user@databricks.com`). This role owns the default `databricks_postgres` database and is a member of `databricks_superuser`, giving it broad privileges to manage database objects. You can create additional roles in your project's default branch or in child branches.

If you manage your project with Terraform and want to bring this implicit owner role under IaC management, see [Typical Lakebase project setup with Terraform](<../terraform_typical_project.md>) for the `replace_existing` adoption pattern.

If you use Declarative Automation Bundles instead, see [Typical Lakebase project setup with Declarative Automation Bundles](<../dabs_typical_project/_index.md>) for the same pattern.

Note

**Postgres role state is independent between branches.** When you create a branch, it reflects the parent's Postgres roles, databases, role memberships, and grants at the time of branching. After branching, each branch evolves independently — roles and databases created, GRANTs and REVOKEs applied, and role attributes or memberships modified on one branch have no effect on any other branch, including the parent. There is no automatic synchronization of role state between branches.

**Project permissions** (CAN USE, CAN MANAGE) work differently: they apply to the entire project and all of its branches. See [Manage project permissions](<../manage_project_permissions/_index.md>).
