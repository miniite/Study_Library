---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Hive metastore federation, the Azure Databricks feature that enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article introduces Hive metastore federation, a feature that enables Unity Catalog to govern tables that are stored in a Hive metastore. You can federate an external Hive metastore or a legacy internal Azure Databricks Hive metastore.

Hive metastore federation can be used for the following use cases:

- As a step in the migration path to Unity Catalog, enabling incremental migration without code adaptation, with some of your workloads continuing to use data registered in your Hive metastore while others are migrated.

  This use case is most suited for organizations that use a legacy internal Azure Databricks Hive metastore today, because federated internal Hive metastores allow both read and write workloads.
- To provide a longer-term hybrid model for organizations that must maintain some data in a Hive metastore alongside their data that is registered in Unity Catalog.

  This use case is most suited for organizations that use an external Hive metastore, because foreign catalogs for these Hive metastores are read-only.

![Diagram that introduces Hive federation](<../../_media/hive_as_unity_1336e2_71fe7f.png>)

## Sections (read in order)

1. [Overview of Hive metastore federation](<01_Overview_of_Hive_metastore_federat.md>)
2. [How does Hive metastore federation compare to using Unity Catalog external tables?](<02_How_does_Hive_metastore_federation.md>)
3. [What does it mean to write to a foreign catalog in a federated Hive metastore?](<03_What_does_it_mean_to_write_to_a_fo.md>)
4. [How do you set up Hive metastore federation?](<04_How_do_you_set_up_Hive_metastore_f.md>)
5. [How do you use Hive metastore federation during migration to Unity Catalog?](<05_How_do_you_use_Hive_metastore_fede.md>)
6. [Frequently asked questions](<06_Frequently_asked_questions.md>)
7. [Requirements and feature support](<07_Requirements_and_feature_support.md>)
