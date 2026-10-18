---
id: "TOOLS/Databricks/MS_Learn/18_Compute/migration/02_Migrate_to_serverless_manually"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from classic compute to serverless compute - Migrate to serverless manually

[← Migrate with the migration agent](<01_Migrate_with_the_migration_agent.md>) · [Prerequisites →](<03_Prerequisites.md>) · section 2/6 of [Migrate from classic compute to serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to migrate workloads from classic compute to serverless compute, including prerequisites, code changes, and a phased migration plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To migrate your workloads from classic compute to serverless compute, follow these steps:

1. **Check prerequisites**: Verify that your workspace, networking, and cloud storage access meet the requirements. See [Prerequisites](#prerequisites).
2. **Update code**: Make any necessary code and configuration changes. See [Update your code](#update-your-code).
3. **Test your workloads**: Validate compatibility and correctness before cutting over. See [Test your workloads](#test-your-workloads).
4. **Choose a performance mode**: Select the performance mode that best matches your workload requirements. See [Choose a performance mode](#choose-a-performance-mode).
5. **Migrate in phases**: Roll out serverless incrementally, starting with new and low-risk workloads. See [Migrate in phases](#migrate-in-phases).
6. **Monitor costs**: Track serverless DBU consumption and set up alerts. See [Monitor costs](#monitor-costs).
