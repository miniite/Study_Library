---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/hive_metastore/05_Hive_metastore_database_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with the legacy Hive metastore alongside Unity Catalog - Hive metastore database connection limits

[← Default catalog](<04_Default_catalog.md>) · [overview ↑](<_index.md>) · section 5/5 of [Work with the legacy Hive metastore alongside Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to work with the Azure Databricks workspace-level Hive metastore alongside the Unity Catalog metastore without using Hive metastore federation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Databricks-hosted legacy Hive metastore has resource limits to ensure reliability, including limits on concurrent (active) connections and connections per hour. If workloads exceed these limits, clusters and jobs might encounter metastore connection errors or fail to start.

To avoid reaching these limits:

- **Migrate to Unity Catalog**: The most effective approach is to upgrade tables and [disable direct access to the Hive metastore](#disable-hms). Unity Catalog doesn't use the legacy Hive metastore, so Hive metastore-specific database connection limits no longer apply. See [Upgrade an Azure Databricks workspace to Unity Catalog](<../upgrade/_index.md>).
- **Optimize workload orchestration to smooth peak concurrency**: Avoid synchronized job and cluster launches, limit burst fan-out, and minimize transient Hive metastore activity spikes that increase the likelihood of connection-limit breaches.

## Disabling Hive metastore access after migration

After you migrate your tables to Unity Catalog, Databricks recommends explicitly disabling direct access to the Hive metastore. By default, Azure Databricks compute clusters continue to connect to the Hive metastore even after migration, unless you explicitly disable Hive metastore access.

You can disable direct access to the Hive metastore across your entire workspace, or individually per compute cluster. See [Disable access to the Hive metastore used by your Azure Databricks workspace](<../disable_hms.md>).
