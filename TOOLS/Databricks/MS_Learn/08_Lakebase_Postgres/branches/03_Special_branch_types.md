---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/branches/03_Special_branch_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Branches - Special branch types

[← Working with branches](<02_Working_with_branches.md>) · [How branching impacts resource consumption →](<04_How_branching_impacts_resource_con.md>) · section 3/5 of [Branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Branching
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Default branch

Each Lakebase project is created with a default branch called `production`, but you can designate any branch as the default. The default branch is exempt from the [concurrently active compute limit](<../manage_projects.md#concurrent-limit>), ensuring it remains available at all times.

### Protected branches

Protected branches have safeguards to prevent accidental changes. They cannot be deleted or reset from their parent, and they're exempt from automatic archival due to inactivity. Protected branches also block project deletion while they exist, ensuring you can't accidentally remove critical infrastructure. In addition, Lakebase prioritizes data for protected branches in its storage cache, prioritizing performance of protected branches over other branches. Each project supports one protected branch. Use protected branches for critical data like production. See [Protected branches](<../protected_branches.md>) for details.
