---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/hive_metastore"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with the legacy Hive metastore alongside Unity Catalog

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to work with the Azure Databricks workspace-level Hive metastore alongside the Unity Catalog metastore without using Hive metastore federation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains one approach to continuing to use the legacy per-workspace Hive metastore when your Azure Databricks workspace is enabled for Unity Catalog.

If your workspace was in service before it was enabled for Unity Catalog, it likely has a Hive metastore that contains data that you might want to continue to use. This article describes how to continue to work with tables that are registered in a Hive metastore.

Important

The per-workspace Hive metastore is a legacy feature, and the instructions provided in this article represent legacy workflows.

Tables in the Hive metastore do not benefit from the full set of security and governance features provided by Unity Catalog, such as built-in auditing, lineage, and access control. Databricks recommends that you migrate those tables and the workloads that reference them to Unity Catalog and [disable direct access to the Hive metastore](#disable-hms).

Two migration paths are available:

- Upgrade all tables registered in the Hive metastore to Unity Catalog.
- Federate your Hive metastore to Unity Catalog using [Hive Metastore federation](<../../06_Data_guides/hms_federation_concepts/_index.md>) for a more gradual approach. Hive metastore federation creates a foreign catalog in Unity Catalog that mirrors the Hive metastore.

See [Upgrade an Azure Databricks workspace to Unity Catalog](<../upgrade/_index.md>).

## Sections (read in order)

1. [Query the legacy Hive metastore in Unity Catalog](<01_Query_the_legacy_Hive_metastore_in.md>)
2. [Access control in Unity Catalog compared to the legacy Hive metastore](<02_Access_control_in_Unity_Catalog_co.md>)
3. [Joins between Unity Catalog and Hive metastore objects](<03_Joins_between_Unity_Catalog_and_Hi.md>)
4. [Default catalog](<04_Default_catalog.md>)
5. [Hive metastore database connection limits](<05_Hive_metastore_database_connection.md>)
