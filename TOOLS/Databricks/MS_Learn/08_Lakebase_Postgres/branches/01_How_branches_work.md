---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/branches/01_How_branches_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Branches - How branches work

[← overview](<_index.md>) · [Working with branches →](<02_Working_with_branches.md>) · section 1/5 of [Branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Branching
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Parent-child relationships

Every branch (except the root branch) has a parent. This creates a hierarchy:

```
production (root branch)
├── staging (child of production)
│   └── feature-test (child of staging)
└── development (child of production)
    └── bugfix-branch (child of development)
```

This hierarchy gives you important isolation: changes you make to a child branch don't affect its parent, and changes to a parent don't automatically appear in children. This isolation extends to Postgres role state and databases as well: roles and databases created, GRANTs and REVOKEs applied, and role attributes modified on one branch have no effect on other branches. When you need updated data from the parent, you can reset the child branch. You can also create branches from any point in the parent's history, which is useful for point-in-time recovery, testing against historical data, or compliance scenarios.

When you create a branch, you choose whether to initialize it from current data or from a specific point in time. See [Create a branch](<../manage_branches/_index.md>) for step-by-step instructions and details on each option.

### Copy-on-write storage

Lakebase uses copy-on-write technology to make parent-child branching efficient. When you create a new branch, it inherits both the schema and data from its parent, but shares the underlying storage through pointers to the same data. Only when you modify data does Lakebase write new data. This means:

- Your branches appear instantly; the size of your database has no impact on branch creation time
- Creating branches has no performance impact on your production workload

Copy-on-write determines how branches are stored, but how a branch is billed depends on whether it expires. See [How branching impacts resource consumption](#understanding-costs).

```
production branch                child branch (at creation)
┌─────────────────┐       ┌─────────────────┐
│  [Data A]       │◄──────│  → Data A       │  (shared)
│  [Data B]       │◄──────│  → Data B       │  (shared)
│  [Data C]       │◄──────│  → Data C       │  (shared)
└─────────────────┘       └─────────────────┘

After modifying data in child branch:
┌─────────────────┐       ┌─────────────────┐
│  [Data A]       │◄──────│  → Data A       │  (shared)
│  [Data B]       │       │  [Data B']      │  (changed)
│  [Data C]       │◄──────│  → Data C       │  (shared)
└─────────────────┘       └─────────────────┘
                          Only changed data is stored separately
```
