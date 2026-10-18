---
id: "TOOLS/Databricks/MS_Learn/18_Compute/migration/03_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from classic compute to serverless compute - Prerequisites

[← Migrate to serverless manually](<02_Migrate_to_serverless_manually.md>) · [Update your code →](<04_Update_your_code.md>) · section 3/6 of [Migrate from classic compute to serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to migrate workloads from classic compute to serverless compute, including prerequisites, code changes, and a phased migration plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin migrating, you might need to update some legacy configurations in your workspace.

| Prerequisite | Action | Details |
| --- | --- | --- |
| Workspace is enabled for Unity Catalog | Migrate from Hive Metastore if needed | [Upgrade an Azure Databricks workspace to Unity Catalog](<../../27_Unity_Catalog/upgrade/_index.md>) |
| Networking configured | Replace VPC peering with NCCs, Private Link, or firewall rules | [Serverless compute plane networking](<../../26_Security_compliance/serverless_network_security.md>) |
| Cloud storage access | Replace legacy data access patterns with Unity Catalog external locations | [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>) |

Confirm your workspace is in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).
