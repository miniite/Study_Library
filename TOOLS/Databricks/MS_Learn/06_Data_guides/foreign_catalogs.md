---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/foreign_catalogs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/foreign-catalogs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage and work with foreign catalogs

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/foreign-catalogs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to work with foreign catalogs that mirror an external database, using Azure Databricks Lakehouse Federation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/foreign-catalogs](https://learn.microsoft.com/en-us/azure/databricks/query-federation/foreign-catalogs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A foreign catalog is a securable object in Unity Catalog that mirrors a database in an external data system. It lets you run read-only queries on that data system from your Azure Databricks workspace, and manage access using Unity Catalog.

You work with a foreign catalog the same way you work with any catalog managed by Unity Catalog, with the differences described in the following table.

| Task | Details | Reference |
| --- | --- | --- |
| View foreign catalog details | Catalog Explorer shows the same details as standard Unity Catalog catalogs, plus the **Connection** used by the foreign catalog and the external database or catalog it mirrors. | [View catalog details](<manage_catalog.md#view-catalog>) |
| Query data in a foreign catalog | You can run read-only queries on tables in a foreign catalog.   - You must use Apache Spark data types in your queries. For a mapping of Spark data types to your external database data types, see the article for your connection type in the left navigation pane. - On dedicated access mode compute, you must own the underlying connection to query data in the foreign catalog. The `CREATE FOREIGN CATALOG` privilege on the connection isn't sufficient. - On standard access mode and serverless compute, standard catalog privileges apply. | [Query data](<query/_index.md>) |
| Grant access to foreign tables | You grant read-only access to foreign tables using standard Unity Catalog privileges. | [Manage privileges in Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>) |
| View data lineage | Azure Databricks tracks data lineage for tables in foreign catalogs the same way it tracks lineage for standard Unity Catalog tables. | [Lineage in Unity Catalog](<../27_Unity_Catalog/data_lineage/_index.md>) |
| Create a foreign catalog | You create a foreign catalog as part of setting up a connection to an external data source. If you use the UI to create the connection, foreign catalog creation is included in that flow. | [Create a foreign catalog](<database_federation/_index.md>) |
