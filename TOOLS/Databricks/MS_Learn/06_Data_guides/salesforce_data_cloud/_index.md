---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/salesforce_data_cloud"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Salesforce Data 360

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Salesforce Data 360 data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud](https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to set up Lakehouse Federation to run federated queries on Salesforce Data 360 data that is not managed by Azure Databricks. To learn more about Lakehouse Federation, see [Connect to external databases and catalogs](<../query_federation.md>)

To connect to your Salesforce Data 360 database using Lakehouse Federation, you must create the following in your Azure Databricks Unity Catalog metastore (workspaces created after November 9, 2023 already have a Unity Catalog metastore provisioned automatically):

- A *connection* to your Salesforce Data 360 database.
- A *foreign catalog* that mirrors your Salesforce Data 360 database in Unity Catalog so that you can use Unity Catalog query syntax and data governance tools to manage Azure Databricks user access to the database.

### Which Salesforce connector should I use?

Databricks offers multiple connectors for Salesforce. There are two zero-copy connectors: the Salesforce Data 360 (formerly Data Cloud) file sharing connector and the Salesforce Data 360 query federation connector. These allow you to query data in Salesforce Data 360 without moving it. There is also a Salesforce ingestion connector that copies data from various Salesforce products, including Salesforce Data 360 and Salesforce Sales Cloud.

The following table summarizes the differences between the Salesforce connectors in Databricks:

| Connector | Use case | Supported Salesforce products |
| --- | --- | --- |
| Salesforce Data 360 file sharing | When you use the Salesforce Data 360 file sharing connector in Lakehouse Federation, Databricks calls Salesforce Data-as-a-Service (DaaS) APIs to read data in the underlying cloud object storage location directly. Queries are run on Databricks compute without using the JDBC protocol. Compared to query federation, file sharing is ideal for federating a large amount of data. It offers improved performance for reading files from multiple data sources and better pushdown capabilities. See [Lakehouse Federation for Salesforce Data 360 File Sharing](<../salesforce_data_cloud_file_sharing.md>). | Salesforce Data 360 |
| Salesforce Data 360 query federation | When you use the Salesforce Data 360 query federation connector in Lakehouse Federation, Databricks uses JDBC to connect to source data and pushes queries down into Salesforce. See [Run federated queries on Salesforce Data 360](<_index.md>). | Salesforce Data 360 |
| Salesforce ingestion | The Salesforce ingestion connector in Lakeflow Connect allows you to create fully-managed ingestion pipelines from Salesforce Platform data. This connector maximizes value by leveraging not only CDP data but also CRM data in the Data + AI Platform. See [Ingest data from Salesforce](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/salesforce-pipeline). | See [Which Salesforce products does the Salesforce ingestion connector support?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/salesforce-faq#sfdc-product-support) |

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Create a Salesforce connected app](<02_Create_a_Salesforce_connected_app.md>)
3. [Create an Azure Databricks connection](<03_Create_an_Azure_Databricks_connect.md>)
4. [Create a foreign catalog](<04_Create_a_foreign_catalog.md>)
5. [Supported pushdowns](<05_Supported_pushdowns.md>)
