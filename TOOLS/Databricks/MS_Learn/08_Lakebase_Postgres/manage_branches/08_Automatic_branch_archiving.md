---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_branches/08_Automatic_branch_archiving"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage branches - Automatic branch archiving

[← Create and manage branches - Delete a branch](<07_Create_and_manage_branches_Delete.md>) · [overview ↑](<_index.md>) · section 8/8 of [Manage branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Create and manage branches in Lakebase Postgres projects for development, testing, and production environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To optimize resource usage, Lakebase automatically archives inactive branches. Archiving is managed by the system. A branch with a running compute is never archived, and a branch without a running compute may be archived after a period of inactivity. Archiving does not affect the branch's data or configuration.

Protected branches are not archived. See [Protected branches](<../protected_branches.md>).

### Unarchiving a branch

You don't need to unarchive a branch manually. Lakebase automatically unarchives a branch when you access it, such as when you connect to it, query it, view its tables, or create a child branch. When a branch is unarchived, its parent branches up to the root branch are also unarchived.

Branches with large amounts of data might have slightly slower connection and query times while unarchiving completes.
