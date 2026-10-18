---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/branches/05_Branch_strategies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Branches - Branch strategies

[← How branching impacts resource consumption](<04_How_branching_impacts_resource_con.md>) · [overview ↑](<_index.md>) · section 5/5 of [Branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Branching
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here are some common ways teams organize their branches:

### Simple (individuals and small teams)

Use your default branch with a single development branch:

```
production
└── development
```

Your `development` branch is where you build new features safely. You can make schema changes, add test data, and experiment without any risk to your production branch. When you're ready, run your tested schema migrations against `production` (using your migration tool), then reset `development` to start the next feature with fresh data.

### With staging

Add a staging branch for pre-production testing:

```
production
├── staging
└── development
```

If you need pre-production testing, maintain a `staging` branch that mirrors your production branch data. Deploy your application there, run integration and performance tests against realistic data, and gain confidence before going live. Periodically reset `staging` from `production` to refresh your test data.

### Per-developer branches

Each developer works in complete isolation:

```
production
└── development
    ├── dev-alice
    ├── dev-bob
    └── dev-charlie
```

This pattern prevents developers from interfering with each other's work and allows everyone to test schema changes independently. Each developer can experiment with their own schema changes and data modifications without affecting others, then apply tested migrations to the shared `development` or `production` branch when ready.

Note

The **staging** and **per-developer** patterns use long-lived branches. A branch with no expiration is billed for its full data size. See [How branching impacts resource consumption](#understanding-costs).

## Additional resources

- [Manage branches](<../manage_branches/_index.md>) to learn how to create, reset, and delete branches
- [Protected branches](<../protected_branches.md>) to safeguard critical branches
