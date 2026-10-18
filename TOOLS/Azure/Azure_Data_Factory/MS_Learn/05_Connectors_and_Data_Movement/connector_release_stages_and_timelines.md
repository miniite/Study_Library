---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_release_stages_and_timelines"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-release-stages-and-timelines"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connector release stages and timelines

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-release-stages-and-timelines)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes release stages and timelines for some connectors of Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-release-stages-and-timelines](https://learn.microsoft.com/en-us/azure/data-factory/connector-release-stages-and-timelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article provides an overview of the release stages and timelines for each connector available in Azure Data Factory.
For comprehensive details on support levels and recommended usage at each stage, please see [this article](<connector_lifecycle_overview.md#release-rhythm>).

> **Note**
> If you encounter any gaps while upgrading your connector to the latest version, please contact for help via the way provided in the [FAQ article](<connector_deprecation_frequently_asked_questi/_index.md>).

| Connector                          | Latest Version | Release Stage                     | End-of-Support Date   | Removal date     |
|------------------------------------|----------------|------------------------------------|-----------------------|-----------------------|
| [Amazon Marketplace Web Service](<connector_amazon_marketplace_web_service.md>) | /              | Removed                 | /                     | /                     |
| [Amazon RDS for Oracle](<connector_amazon_rds_for_oracle/_index.md>)                          | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed          | October 31, 2025         | March 31, 2026      |
| [Amazon Redshift](<connector_amazon_redshift/_index.md>)                          | version 2.0    | GA          | /                   | /                   |
|                                    | version 1.0    | Removed      | March 31, 2026      | April 30, 2026                   |
| [Azure Database for MariaDB](<connector_azure_database_for_mariadb/_index.md>)         | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [Azure Database for PostgreSQL](<connector_azure_database_for_postgresql/_index.md>)   | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | GA                                | To be determined      | /                     |
| [Azure SQL Database](<connector_azure_sql_database/_index.md>) | version 2.0  | GA                           | /                      | /                      |
|                                                       | version 1.0  | GA                           | To be determined       |/      |
| [Azure SQL Managed Instance](<connector_azure_sql_managed_instance/_index.md>) | version 2.0  | GA                | /                      | /                      |
|                                                       | version 1.0  | GA                           | To be determined       | /     |
| [Azure Synapse Analytics](<connector_azure_sql_data_warehouse/_index.md>) | version 2.0  | GA                  | /                      | /                      |
|                                                       | version 1.0  | GA                           | To be determined       | /    |
| [Cassandra](<connector_cassandra/_index.md>)                          | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed         | July 31, 2025         | September 30, 2025    |
| [Concur (Preview)](<connector_concur/_index.md>)                   | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [Couchbase (Preview)](<connector_couchbase/_index.md>)                | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [Drill](<connector_drill/_index.md>)                              | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [Google BigQuery V2](<connector_google_bigquery/_index.md>)                    | version 1.1    | GA                                | /                   | /                   |
|                                    | version 1.0    | GA                                | /                   | /                   |
| [Google BigQuery V1](<connector_google_bigquery_legacy/_index.md>)   | /              | Removed                   | October 31, 2024      | September 30, 2025    |
| [Greenplum](<connector_greenplum/_index.md>)                        | version 2.0    | GA                   | /                   | /                   |
|                                    | version 1.0    | Removed                                | August 31, 2025     | September 30, 2025                    |
| [HBase](<connector_hbase/_index.md>)                              | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [Hive](<connector_hive/_index.md>)                          | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed         | September 30, 2025         | October 31, 2025    |
| [HubSpot](<connector_hubspot/_index.md>)                          | version 2.0    |GA                            | /                   | /                   |
|                                    | version 1.0    | Removed          | October 22, 2025         | November 22, 2025      |
| [Impala](<connector_impala/_index.md>)                          | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed          | September 30, 2025         | October 31, 2025    |
| [Jira](<connector_jira/_index.md>)                          | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed          | March 31, 2026         | April 30, 2026   |
| [Magento (Preview)](<connector_magento.md>)                  | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [MariaDB](<connector_mariadb/_index.md>)                            | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed                    | October 31, 2024      | September 30, 2025    |
| [Marketo (Preview)](<connector_marketo.md>)                  | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [MySQL](<connector_mysql/_index.md>)                              | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed                | October 31, 2024      | September 30, 2025    |
| [Netezza](<connector_netezza/_index.md>)                          | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed          | September 30, 2025         | October 31, 2025    |
| [Oracle](<connector_oracle/_index.md>)                             | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed          | October 31, 2025         | March 31, 2026      |
| [Oracle Eloqua (Preview)](<connector_oracle_eloqua.md>)      | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [Oracle Responsys (Preview)](<connector_oracle_responsys.md>) | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [Oracle Service Cloud (Preview)](<connector_oracle_service_cloud.md>) | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [PayPal (Preview)](<connector_paypal.md>)                   | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [Phoenix](<connector_phoenix/_index.md>)                            | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [PostgreSQL V2](<connector_postgresql/_index.md>)                   | /              | GA                                | /                   | /                   |
| [PostgreSQL V1](<connector_postgresql_legacy/_index.md>)            | /              | Removed                    | October 31, 2024      | September 30, 2025    |
| [Presto](<connector_presto/_index.md>)                             | version 2.0    | GA                           | /                   | /                   |
|                                    | version 1.0    | Removed                             | August 31, 2025      | September 30, 2025                    |
| [QuickBooks Online](<connector_quickbooks/_index.md>)                        | version 2.0    | GA                    | /                   |
|                                    | version 1.0    | Removed                                | August 31, 2025     | September 30, 2025                    |
| [Salesforce V2](<connector_salesforce/_index.md>)                   | /              | GA                                | /                   | /                   |
| [Salesforce V1](<connector_salesforce_legacy/_index.md>)            | /              | Removed          | June 30, 2025         | September 30, 2025    |
| [Salesforce Marketing Cloud](<connector_salesforce_marketing_cloud/_index.md>) | /              | Removed                    | December 31, 2024     | December 31, 2024     |
| [Salesforce Service Cloud V2](<connector_salesforce_service_cloud/_index.md>) | /              | GA                                | /                   | /                   |
| [Salesforce Service Cloud V1](<connector_salesforce_service_cloud_legacy/_index.md>) | /              | Removed         | June 30, 2025         | September 30, 2025    |
| [ServiceNow V2](<connector_servicenow/_index.md>)                   | /              | GA                                | /                   | /                   |
| [ServiceNow V1](<connector_servicenow_legacy/_index.md>)            | /              | Removed          | June 30, 2025         | September 30, 2025    |
| [Shopify](<connector_shopify/_index.md>)                        | version 2.0    | GA                     | /                   |/
|                                    | version 1.0    | Removed                                 | October 22, 2025     | November 22, 2025                    |
| [Snowflake V2](<connector_snowflake/_index.md>)                     | version 1.1    | GA                                | /                   | /                   |
|                                    | version 1.0    | GA                                | /                   | /                   |
| [Snowflake V1](<connector_snowflake_legacy/_index.md>)              | /              | Removed        | June 30, 2025         | September 30, 2025    |
| [Spark](<connector_spark/_index.md>)                               | version 2.0    | GA                 | /                   | /                   |
|                                    | version 1.0    | Removed                          |September 30, 2025     | October 31, 2025                  |
| [SQL Server](<connector_sql_server/_index.md>)                 | version 2.0  | GA                           | /                      | /                      |
|                                                       | version 1.0  | GA                           | To be determined       | /       |
| [Square](<connector_square/_index.md>)                        | version 2.0    | GA                     | /                   |/
|                                    | version 1.0    | Removed                                | October 15, 2025     | November 15, 2025                    |
| [Teradata](<connector_teradata/_index.md>)                          | version 2.0    | GA                  | /                   | /                   |
|                                    | version 1.0    | Removed                                | September 30, 2025     | October 31, 2025                     |
| [Vertica](<connector_vertica/_index.md>)                            | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed       | July 31, 2025         | September 30, 2025    |
| [Xero](<connector_xero/_index.md>)                            | version 2.0    | GA                                | /                   | /                   |
|                                    | version 1.0    | Removed  | March 31, 2026         | April 30, 2026    |
| [Zoho (Preview)](<connector_zoho/_index.md>)                        | /              | Removed                    | December 31, 2024     | December 31, 2024     |

## Related content

- [Connector overview](<connector_overview/_index.md>)  
- [Connector lifecycle overview ](<connector_lifecycle_overview.md>)
- [Connector upgrade guidance](<connector_upgrade_guidance.md>)  
- [Connector upgrade advisor](<connector_upgrade_advisor.md>)  
- [Connector upgrade FAQ](<connector_deprecation_frequently_asked_questi/_index.md>)
