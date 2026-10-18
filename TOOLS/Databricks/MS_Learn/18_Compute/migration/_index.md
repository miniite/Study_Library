---
id: "TOOLS/Databricks/MS_Learn/18_Compute/migration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from classic compute to serverless compute

**Learn page, split into 6 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to migrate workloads from classic compute to serverless compute, including prerequisites, code changes, and a phased migration plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Migrate your workloads from classic compute to serverless compute. Serverless compute handles provisioning, scaling, runtime upgrades, and optimization automatically.

Most classic workloads can migrate with minimal or no code changes. This page focuses on those workloads. Some features, such as `df.cache`, are not yet supported on serverless, but will not require code changes once available. Certain workloads that depend on R or Scala notebooks require classic compute and will not be able to migrate to serverless. For a full list of current limitations, see [Serverless compute limitations](<../limitations/_index.md>).

## Sections (read in order)

1. [Migrate with the migration agent](<01_Migrate_with_the_migration_agent.md>)
2. [Migrate to serverless manually](<02_Migrate_to_serverless_manually.md>)
3. [Prerequisites](<03_Prerequisites.md>)
4. [Update your code](<04_Update_your_code.md>)
5. [Test your workloads](<05_Test_your_workloads.md>)
6. [Additional resources](<06_Additional_resources.md>)
