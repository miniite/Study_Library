---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/data_warehousing_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/data-warehousing-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data warehousing architecture

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/data-warehousing-concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Architecture and patterns for data warehousing on Azure Databricks including lakehouse architecture, medallion patterns, and data modeling approaches.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/data-warehousing-concepts](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/data-warehousing-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data warehousing refers to collecting and storing data from multiple sources so it can be quickly accessed for business insights and reporting. This page contains key concepts for building a data warehouse in your data lakehouse.

## Data warehousing in your lakehouse

The lakehouse architecture and Databricks SQL bring cloud data warehousing capabilities to your data lakes. Using familiar data structures, relations, and management tools, you can model a highly-performant, cost-effective data warehouse that runs directly on your data lake. For more information, see [What is a lakehouse?](<../02_What_is_Databricks/lakehouse.md>)

![Lakehouse architecture with a top layer that includes data warehousing, data engineering, data streaming, and data science and ML](<../_media/lakehouse_dw_highlight_8a8ade_49e3e2.png>)

As with a traditional data warehouse, you model data according to business requirements and then serve it to your end users for analytics and reports. Unlike a traditional data warehouse, you can avoid siloing your business analytics data or creating redundant copies that quickly become stale.

Building a data warehouse inside your lakehouse allows you to bring all your data into a single system and take advantage of features such as Unity Catalog and Delta Lake.

[Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>) adds a unified governance model so that you can secure and audit data access and provide lineage information on downstream tables. [Delta Lake](<../21_Tables/delta/_index.md>) adds ACID transactions and schema evolution, among other powerful tools for keeping your data reliable, scalable, and high-quality.

## What is Databricks SQL?

Note

Databricks SQL Serverless is not available in Azure China. Databricks SQL is not available in Azure Government regions.

Databricks SQL is the collection of services that bring data warehousing capabilities and performance to your existing data lakes. Databricks SQL supports open formats and standard ANSI SQL. An in-platform SQL editor and dashboarding tools allow team members to collaborate with other Azure Databricks users directly in the workspace. Databricks SQL also integrates with a variety of tools so that analysts can author queries and dashboards in their favorite environments without adjusting to a new platform.

Databricks SQL provides general compute resources that are executed against the tables in the lakehouse. Databricks SQL is powered by [SQL warehouses](<../18_Compute/sql_warehouse.md>), formerly called SQL endpoints, offering scalable SQL compute resources decoupled from storage.

See [SQL warehouses](<../18_Compute/sql_warehouse.md>) for more information on SQL Warehouse defaults and options.

Databricks SQL integrates with Unity Catalog, allowing you to discover, audit, and govern data assets from one place. To learn more, see [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>)

## Data modeling on Azure Databricks

A lakehouse supports a variety of modeling styles. The following image shows how data is curated and modeled as it moves through different layers of a lakehouse.

![A diagram showing various data models at each level of the medallion lakehouse architecture.](<../_media/dw_lakehouse_layers_83d4ca_306a52.png>)

### Medallion architecture

The medallion architecture is a data design pattern that describes a series of incrementally refined data layers that provide a basic structure in the lakehouse. The bronze, silver, and gold layers signify increasing levels of data quality, with gold representing the highest quality. For more information, see [What is the medallion lakehouse architecture?](<../17_Architecture/medallion/_index.md>).

Inside a lakehouse, each layer can contain one or more tables. The data warehouse is modeled in the silver layer and feeds specialized data marts in the gold layer.

### Bronze layer

Data can enter your lakehouse in any format and through any combination of batch or streaming transactions. The bronze layer provides the landing space for all of your raw data in its original format. That data is converted to Delta tables.

### Silver layer

The silver layer brings the data from different sources together. For the part of the business that focuses on data science and machine learning applications, this is where you start to curate meaningful data assets. This process is often marked by a focus on speed and agility.

The silver layer is also where you can carefully integrate data from disparate sources to build a data warehouse in alignment with your existing business processes. Often, this data follows a Third Normal Form (3NF) or Data Vault model. Specifying primary and foreign key constraints allows end users to understand table relationships when using Unity Catalog. Your data warehouse should serve as the single source of truth for your data marts.

The data warehouse itself is schema-on-write and atomic. It is optimized for change, so you can quickly modify the data warehouse to match your current needs when your business processes change or evolve.

### Gold layer

The gold layer is the presentation layer, which can contain one or more data marts. Frequently, data marts are dimensional models in the form of a set of related tables that capture a specific business perspective.

The gold layer also houses departmental and data science sandboxes to enable self-service analytics and data science across the enterprise. Providing these sandboxes and their own separate compute clusters prevents the Business teams from creating copies of data outside the lakehouse.

## Next steps

To learn more about the principles and best practices for implementing and operating a lakehouse using **Azure Databricks**, see [Lakehouse architecture](<../17_Architecture/lakehouse_architecture.md>).
