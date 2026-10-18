---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/database_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is query federation?

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about catalog federation in Databricks Lakehouse Federation and how to use it to query an external Hive metastore, AWS Glue, a legacy internal Databricks Hive metastore, or Snowflake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/database-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With query federation, queries are pushed down to the foreign database using JDBC APIs. The query is executed both in Databricks and using remote compute. Query federation is used for sources like MySQL, PostgreSQL, Redshift, Teradata, and more.

![Query federation overview diagram](<../../_media/query_federation_diagram_596129_f01322.png>)

## Sections (read in order)

1. [Why use Lakehouse Federation?](<01_Why_use_Lakehouse_Federation.md>)
2. [Query federation vs. Lakeflow Connect](<02_Query_federation_vs_Lakeflow_Conne.md>)
3. [Connection requirements](<03_Connection_requirements.md>)
4. [Create a connection](<04_Create_a_connection.md>)
5. [Create a foreign catalog](<05_Create_a_foreign_catalog.md>)
6. [Refresh metadata](<06_Refresh_metadata.md>)
7. [Limitations](<07_Limitations.md>)
