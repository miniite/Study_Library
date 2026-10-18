---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/branches/04_How_branching_impacts_resource_con"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Branches - How branching impacts resource consumption

[← Special branch types](<03_Special_branch_types.md>) · [Branch strategies →](<05_Branch_strategies.md>) · section 4/5 of [Branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Branching
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With branches, you pay for compute and storage separately.

**Compute**: Each branch has its own compute that you can scale independently. You pay only for active compute hours. Computes scale to zero when idle. This means a development branch you use occasionally costs far less than running a dedicated development server 24/7.

**Storage**: How a branch is billed for storage depends on whether it has an expiration:

- An **expiring** branch is billed only for the data that changes on it. Through copy-on-write, it shares its parent's unchanged data. For example, if you modify 1GB of data on an expiring branch of a 100GB database, you pay for approximately 1GB of storage, not a full 100GB copy.
- A **permanent** branch, one with no expiration, is billed for its full data size, like an independent database, even when its data differs only slightly from its parent.

Warning

Making a branch permanent means you pay for its full data size, not just the data that changes on it. Setting a branch to never expire is always a deliberate choice: you select **Never** for **Auto-delete** when you create the branch, or you remove the expiration from an existing branch. If you only need a short-lived copy, keep an expiration so the branch is billed only for what changes on it. See [Branch expiration](<../manage_branches/_index.md>).
