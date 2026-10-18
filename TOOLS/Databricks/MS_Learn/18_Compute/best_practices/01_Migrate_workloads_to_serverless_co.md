---
id: "TOOLS/Databricks/MS_Learn/18_Compute/best_practices/01_Migrate_workloads_to_serverless_co"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for serverless compute - Migrate workloads to serverless compute

[← overview](<_index.md>) · [Networking and connectivity →](<02_Networking_and_connectivity.md>) · section 1/6 of [Best practices for serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Best practices for serverless compute in Databricks, including performance mode selection, dependency management, networking, and cost monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For step-by-step instructions on migrating from classic compute to serverless, including prerequisites, required code changes, testing strategies, and a phased rollout plan, see [Migrate from classic compute to serverless compute](<../migration/_index.md>).

### Specify Python package versions

When migrating to serverless compute, pin your Python packages to specific versions to ensure reproducible environments. If you don't specify a version, the package may resolve to a different version based on the serverless environment version, which can increase latency as new packages need to be installed.

For example, your `requirements.txt` file should include specific package versions, like this:

```text
numpy==2.2.2
pandas==2.2.3
```

### Use unique names for temporary views

Serverless compute uses Spark Connect, a client-server architecture that evaluates temporary views lazily. This behavior differs from the classic Spark architecture and can cause errors when code reuses the same temporary view name, such as in a loop.

To avoid errors, use unique names for all temporary views in your code.
