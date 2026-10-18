---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_concepts/01_Overview_of_Hive_metastore_federat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore - Overview of Hive metastore federation

[← overview](<_index.md>) · [How does Hive metastore federation compare to using Unity Catalog external tables? →](<02_How_does_Hive_metastore_federation.md>) · section 1/7 of [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn about Hive metastore federation, the Azure Databricks feature that enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Hive metastore federation, you create a connection from your Azure Databricks workspace to your Hive metastore, and Unity Catalog crawls the Hive metastore to populate a foreign catalog, sometimes called a *federated catalog*, that enables your organization to work with your Hive metastore tables in Unity Catalog, providing centralized access controls, lineage, search, and more.

Federated Hive metastores that are external to your Azure Databricks workspace allow reads using Unity Catalog. Internal Hive metastores allow reads and writes, updating the Hive metastore metadata as well as the Unity Catalog metadata when you write.

When you query foreign tables in a federated Hive metastore, Unity Catalog provides the governance layer, performing functions such as access control checks and auditing, while queries are executed using Hive metastore semantics. For example, if a user queries a table stored in Parquet format in a foreign catalog, then:

- Unity Catalog checks if the user has access to the table and infers lineage for the query.
- The query itself runs against the underlying Hive metastore, leveraging the latest metadata and partition information stored there.

![Diagram that shows the relationship between the HMS, Unity Catalog, and Databricks workloads in a Hive federation scenario](<../../_media/hive_federation_diagram_b19a88_e16b90.png>)
