---
id: "TOOLS/Databricks/MS_Learn/18_Compute/best_practices/03_Serverless_environment_versions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for serverless compute - Serverless environment versions

[← Networking and connectivity](<02_Networking_and_connectivity.md>) · [Choose a performance mode →](<04_Choose_a_performance_mode.md>) · section 3/6 of [Best practices for serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Best practices for serverless compute in Databricks, including performance mode selection, dependency management, networking, and cost monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless compute uses environment versions instead of traditional Databricks Runtime versions. This represents a shift in how you manage workload compatibility:

- **Databricks Runtime approach**: You select a specific Databricks Runtime version for your workload and manage upgrades manually to maintain compatibility.
- **Serverless approach**: You write code against an environment version, and Azure Databricks independently upgrades the underlying server.

Environment versions provide a stable client API that ensures your workload remains compatible while Azure Databricks independently delivers performance improvements, security enhancements, and bug fixes without requiring code changes to your workloads.

Each environment version includes updated system libraries, features, and bug fixes, while maintaining backward compatibility for workloads. Azure Databricks supports each environment version for three years from its release date, providing a predictable lifecycle for planning upgrades.

To select a base environment for your serverless workload, see  [Select a base environment](<../dependencies/_index.md>). For details about available environment versions and their features, see [Environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/).

## Manage dependencies

Serverless compute does not support init scripts. Instead, use [serverless environments](<../dependencies/_index.md>) to install and manage libraries for your serverless workloads. Environments cache installed packages, which reduces startup latency for subsequent runs.

To use libraries from a private repository, configure pre-signed URLs for authenticated repository access in your environment settings.
