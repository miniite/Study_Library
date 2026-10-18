---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_branches"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage branches

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches)

<!-- explainer:start -->
> **From Microsoft Learn** - Create and manage branches in Lakebase Postgres projects for development, testing, and production environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create and manage branches to support different development workflows, testing scenarios, and production environments. Branches allow you to work with isolated database environments without affecting production.

Note

**About branch management permissions:**

- To create, delete, or update branches, you need CAN MANAGE permission on the project. See [Manage project permissions](<../manage_project_permissions/_index.md>).
- To create databases or roles within a branch, or to view and list branches and branch resources, you need CAN USE or CAN MANAGE permission on the project.
- To learn about how branching works, including parent-child relationships, copy-on-write storage, and branch strategies, see [Database branches](<../branches/_index.md>).

## Sections (read in order)

1. [Understanding branches](<01_Understanding_branches.md>)
2. [Create and manage branches - Create a branch](<02_Create_and_manage_branches_Create.md>)
3. [Create and manage branches - View branches](<03_Create_and_manage_branches_View_br.md>)
4. [Create and manage branches - Compare branch schemas](<04_Create_and_manage_branches_Compare.md>)
5. [Create and manage branches - Update branch settings](<05_Create_and_manage_branches_Update.md>)
6. [Create and manage branches - Reset branch from parent](<06_Create_and_manage_branches_Reset_b.md>)
7. [Create and manage branches - Delete a branch](<07_Create_and_manage_branches_Delete.md>)
8. [Automatic branch archiving](<08_Automatic_branch_archiving.md>)
