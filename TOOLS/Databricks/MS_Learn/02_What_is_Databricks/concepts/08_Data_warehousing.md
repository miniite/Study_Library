---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/concepts/08_Data_warehousing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks components - Data warehousing

[← AI and machine learning](<07_AI_and_machine_learning.md>) · [overview ↑](<_index.md>) · section 8/8 of [Azure Databricks components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn fundamental Azure Databricks components such as workspaces, data objects, clusters, machine learning models, and access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts](https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data warehousing refers to collecting and storing data from multiple sources so it can be quickly accessed for business insights and reporting. Databricks SQL is the collection of services that bring data warehousing capabilities and performance to your existing data lakes. See [Data warehousing architecture](<../../09_Data_warehousing/data_warehousing_concepts.md>).

### Query

A query is a valid SQL statement that allows you to interact with your data. You can author queries using the in-platform [SQL editor](<../../09_Data_warehousing/sql_editor.md>), or connect using a [SQL connector, driver, or API](<../../23_Developers/sql_drivers_tools.md>). See [Access and manage saved queries](<../../09_Data_warehousing/queries.md>) to learn more about how to work with queries.

### SQL warehouse

A computation resource on which you run SQL queries. There are three types of SQL warehouses: Classic, Pro, and Serverless. Azure Databricks recommends using serverless warehouses where available. See [SQL warehouse types](<../../18_Compute/warehouse_types.md>) to compare available features for each warehouse type.

### Query history

A list of executed queries and their performance characteristics. Query history allows you to monitor query performance, helping you identify bottlenecks and optimize query runtimes. See [Query history](<../../09_Data_warehousing/query_history.md>).

### Visualization

A graphical presentation of the result of running a query. See [Visualizations in Databricks notebooks and SQL editor](<../../06_Data_guides/visualizations.md>).

### Dashboard

A presentation of data visualizations and commentary. You can use dashboards to automatically send reports to anyone in your Azure Databricks account. Use the Genie Code to help you build visualizations based on natural language prompts. See [Dashboards](<../../16_Business_intelligence/dashboards.md>). You can also create a dashboard from a notebook. See [Dashboards in Databricks notebooks](<../../20_Notebooks/dashboards.md>).
