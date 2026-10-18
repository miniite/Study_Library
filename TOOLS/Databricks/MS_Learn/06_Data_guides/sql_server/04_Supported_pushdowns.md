---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sql_server/04_Supported_pushdowns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Microsoft SQL Server - Supported pushdowns

[← Create a foreign catalog](<03_Create_a_foreign_catalog.md>) · [Data type mappings →](<05_Data_type_mappings.md>) · section 4/5 of [Run federated queries on Microsoft SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to configure Databricks Lakehouse Federation to run federated queries on Microsoft SQL Server data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the pushdown operations supported for SQL Server, along with the compute required for each.

| Pushdown | Supported compute |
| --- | --- |
| Filters | Supported All compute |
| Contains, Startswith, Endswith | Supported All compute |
| Limit | Supported All compute |
| Mathematical functions (partial, filter expressions only) | Supported All compute |
| Miscellaneous functions (such as Alias, Cast, SortOrder; partial, filter expressions only) | Supported All compute |
| Projections | Supported All compute |
| String functions (partial, filter expressions only) | Supported All compute |
| Aggregates | Supported Databricks Runtime 13.3 LTS and above, and SQL warehouses |
| Arithmetic operators (such as +, -, \*, %, /; not supported if ANSI is disabled) | Supported Databricks Runtime 13.3 LTS and above, and SQL warehouses |
| Boolean operators (such as =, <=>, <, <=, >, >=) | Supported Databricks Runtime 13.3 LTS and above, and SQL warehouses |
| Bitwise operators (&, |, ^ and ~) | Supported Databricks Runtime 13.3 LTS and above, and SQL warehouses |
| Sorting, when used with limit | Supported Databricks Runtime 13.3 LTS and above, and SQL warehouses |
| Joins | Supported Databricks Runtime 17.2 and above and SQL warehouse compute. This pushdown is in [Public Preview](<../performance_recommendations/_index.md>); enable the **Join Pushdown for Federated Queries** toggle on the **Previews** page. |
| Window functions | Not supported Not supported |
