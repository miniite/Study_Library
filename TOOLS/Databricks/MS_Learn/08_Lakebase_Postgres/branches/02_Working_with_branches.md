---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/branches/02_Working_with_branches"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Branches - Working with branches

[← How branches work](<01_How_branches_work.md>) · [Special branch types →](<03_Special_branch_types.md>) · section 2/5 of [Branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Branching
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Branch reset

Branch reset instantly updates a child branch to match its parent's current state. This is useful when you want to refresh your development or staging branch with the latest data from its parent. The operation completes instantly using copy-on-write technology, and your connection details remain the same.

Branch reset only works one direction (parent → child). To move changes from child to parent, use your standard migration tools to apply schema changes. See [Reset a branch](<../manage_branches/_index.md>) for detailed steps and scenarios.

### Point-in-time recovery

You can create a branch from a specific point in time within your restore window, which is useful for recovering from data errors like accidental deletions, investigating past issues, or accessing historical data for auditing and compliance purposes. For example, if a critical table was dropped yesterday at 10:23 AM, you can create a branch set to 10:22 AM to extract the missing data. Similarly, you can create branches reflecting your database state at specific dates for financial reconciliations, regulatory audits, or forensic analysis. Unlike branch reset (which updates an existing branch in-place), point-in-time recovery creates a new root branch from historical data while leaving your original branch unchanged and operational. See [Point-in-time restore](<../point_in_time_restore.md>) for details.
