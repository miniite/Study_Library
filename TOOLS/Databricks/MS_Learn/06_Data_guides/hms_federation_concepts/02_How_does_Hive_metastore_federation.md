---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_concepts/02_How_does_Hive_metastore_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore - How does Hive metastore federation compare to using Unity Catalog external tables?

[← Overview of Hive metastore federation](<01_Overview_of_Hive_metastore_federat.md>) · [What does it mean to write to a foreign catalog in a federated Hive metastore? →](<03_What_does_it_mean_to_write_to_a_fo.md>) · section 2/7 of [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn about Hive metastore federation, the Azure Databricks feature that enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog has the ability to create [external tables](<../cloud_storage/_index.md>), taking data that already exists in an arbitrary cloud storage location and registering it in Unity Catalog as a table. This section explores the differences between external and foreign tables in a federated Hive metastore.

Both table types have the following properties:

- Can be used to register an arbitrary location in cloud storage as a table.
- Can apply Unity Catalog permissions and fine-grained access controls.
- Can be viewed in lineage for queries that reference them.

Foreign tables in a federated Hive metastore have the following properties:

- Are automatically discovered based on crawling a Hive metastore. As soon as tables are created in the Hive metastore, they are surfaced and available to query in the Unity Catalog foreign catalog.
- Allow tables to be defined with Hive semantics such as Hive SerDes and partitions.
- Allow tables to have overlapping paths with other tables in foreign catalogs.
- Allow tables to be located in [DBFS root](<../dbfs.md>) locations.
- Include views that are defined in Hive metastore.

In this way you can think of foreign tables in a federated Hive metastore as offering backwards compatibility with Hive metastore, allowing workloads to use Hive-only semantics but with governance provided by Unity Catalog.

However, some Unity Catalog features are not available on foreign tables, for example:

- Features available only for Unity Catalog managed tables, such as predictive optimization.
- AI Search, OpenSharing, data quality monitoring, and online tables.
- Some feature store functionality, including feature store creation, model serving creation, feature spec creation, model logging and batch scoring.

Performance can be marginally worse than workloads on Unity Catalog or Hive metastore because both Hive metastore and Unity Catalog are on the query path of a foreign table.

For more information about supported functionality, see [Requirements and feature support](#support).
