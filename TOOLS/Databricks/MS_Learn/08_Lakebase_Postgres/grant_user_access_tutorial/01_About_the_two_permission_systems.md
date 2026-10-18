---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/grant_user_access_tutorial/01_About_the_two_permission_systems"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/grant-user-access-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Grant project and database access to a new user - About the two permission systems

[← overview](<_index.md>) · [Scenario: Add a data analyst with read-write access →](<02_Scenario_Add_a_data_analyst_with_r.md>) · section 1/3 of [Tutorial: Grant project and database access to a new user](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to grant Lakebase project and database access to users, including project permissions and Postgres roles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/grant-user-access-tutorial](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/grant-user-access-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase Postgres uses two layers of permissions:

1. **Project permissions (ACLs)**: Control platform-level actions, such as creating branches, managing computes, and managing project settings. These are managed through the Lakebase App.
2. **Postgres role permissions**: Control access to data within the database itself. These are managed through standard Postgres `GRANT` commands.

These systems have **no automatic synchronization**. You can grant these permissions independently or together, depending on your organization's requirements:

- Grant both layers to users who need platform access and database access.
- Grant only project permissions to users who manage infrastructure but don't need to query data.
- Grant only database access to users who need to query data but don't need to manage Lakebase resources (they can connect using tools like `psql` with connection details).

**This tutorial shows how to set up both layers of access:**

- Grant project permissions so users can work with Lakebase platform resources (this tutorial uses CAN MANAGE for full access, and you can also grant CAN USE for view-and-use-only access)
- Create a Postgres role with appropriate database privileges for connecting to and querying the database

## Default permissions

All workspace users inherit CAN CREATE permission by default, which allows viewing and creating projects. To grant additional access to your project's resources and databases, you must explicitly assign CAN USE or CAN MANAGE.

## Prerequisites

- A Lakebase project with a database
- Workspace admin or CAN MANAGE permission on the project
- The user's Azure Databricks identity (email address) in the same workspace where the project was created
