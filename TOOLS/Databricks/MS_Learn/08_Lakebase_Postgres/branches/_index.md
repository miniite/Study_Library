---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/branches"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Branches

**Learn page, split into 5 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches)

<!-- explainer:start -->
> **From Microsoft Learn** - Branching
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Branching in Lakebase lets you version, test, and evolve your data environment safely, similar to branching your code in Git. You can instantly create isolated, fully functional branches for development, experimentation, or testing schema changes, without impacting production workloads.

By default, Lakebase creates a single `production` branch when you create a new project. This is your default branch, meant to house your application's production data.

You can create additional branches as needed to fit your workflow. For example, add a `development` branch for building and testing, a `staging` branch for pre-production testing, or create per-developer branches for complete isolation. Each branch operates independently, so changes in a child never affect its parent. With branch reset, you can refresh any child branch from its parent to get the latest schema and data, without data seeding or teardown scripts.

## Sections (read in order)

1. [How branches work](<01_How_branches_work.md>)
2. [Working with branches](<02_Working_with_branches.md>)
3. [Special branch types](<03_Special_branch_types.md>)
4. [How branching impacts resource consumption](<04_How_branching_impacts_resource_con.md>)
5. [Branch strategies](<05_Branch_strategies.md>)
