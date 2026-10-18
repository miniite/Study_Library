---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_pipelines_activities/02_Data_movement_activities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipelines and activities in Azure Data Factory and Azure Synapse Analytics - Data movement activities

[← Overview](<01_Overview.md>) · [Data transformation activities →](<03_Data_transformation_activities.md>) · section 2/10 of [Pipelines and activities in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how to use pipelines and activities in Azure Data Factory and Azure Synapse Analytics to create data-driven workflows for data movement and processing scenarios.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Copy Activity in Data Factory copies data from a source data store to a sink data store. Data Factory supports the data stores listed in the table in this section. Data from any source can be written to any sink. 

For more information, see [Copy Activity - Overview](<../../05_Connectors_and_Data_Movement/copy_activity_overview/_index.md>) article.

Select a data store to learn how to copy data to and from that store.

| Category | Data store | Supported as a source | Supported as a sink | Supported by [Azure IR](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/02_Azure_integration_runtime.md#azure-integration-runtime>) | Supported by [self-hosted IR](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/03_Self_hosted_integration_runtime.md#self-hosted-integration-runtime>) |
|:--- |:--- |:--- |:--- |:--- |:--- |
| **Azure** |[Azure Blob storage](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure AI Search index](<../../05_Connectors_and_Data_Movement/connector_azure_search/_index.md>) | |✓ |✓ |✓  |
| &nbsp; |[Azure Cosmos DB for NoSQL](<../../05_Connectors_and_Data_Movement/connector_azure_cosmos_db/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Cosmos DB for MongoDB](<../../05_Connectors_and_Data_Movement/connector_azure_cosmos_db_mongodb_api/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Data Explorer](<../../05_Connectors_and_Data_Movement/connector_azure_data_explorer/_index.md>) |✓ |✓ |✓ |✓ |
| &nbsp; |[Azure Data Lake Storage Gen1](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Data Lake Storage Gen2](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Database for MariaDB](<../../05_Connectors_and_Data_Movement/connector_azure_database_for_mariadb/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Azure Database for MySQL](<../../05_Connectors_and_Data_Movement/connector_azure_database_for_mysql/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Database for PostgreSQL](<../../05_Connectors_and_Data_Movement/connector_azure_database_for_postgresql/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Databricks Delta Lake](<../../05_Connectors_and_Data_Movement/connector_azure_databricks_delta_lake/_index.md>) |✓ |✓ |✓ |✓ |
| &nbsp; |[Azure Files](<../../05_Connectors_and_Data_Movement/connector_azure_file_storage/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure SQL Database](<../../05_Connectors_and_Data_Movement/connector_azure_sql_database/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Synapse Analytics](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Table storage](<../../05_Connectors_and_Data_Movement/connector_azure_table_storage/_index.md>) |✓ |✓ |✓ |✓  |
| **Database** |[Amazon RDS for Oracle](<../../05_Connectors_and_Data_Movement/connector_amazon_rds_for_oracle/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Amazon RDS for SQL Server](<../../05_Connectors_and_Data_Movement/connector_amazon_rds_for_sql_server/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Amazon Redshift](<../../05_Connectors_and_Data_Movement/connector_amazon_redshift/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[DB2](<../../05_Connectors_and_Data_Movement/connector_db2/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Drill](<../../05_Connectors_and_Data_Movement/connector_drill/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Google BigQuery](<../../05_Connectors_and_Data_Movement/connector_google_bigquery/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Greenplum](<../../05_Connectors_and_Data_Movement/connector_greenplum/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[HBase](<../../05_Connectors_and_Data_Movement/connector_hbase/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Hive](<../../05_Connectors_and_Data_Movement/connector_hive/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Apache Impala](<../../05_Connectors_and_Data_Movement/connector_impala/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Informix](<../../05_Connectors_and_Data_Movement/connector_informix/_index.md>) |✓ |✓ | |✓  |
| &nbsp; |[MariaDB](<../../05_Connectors_and_Data_Movement/connector_mariadb/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Microsoft Access](<../../05_Connectors_and_Data_Movement/connector_microsoft_access/_index.md>) |✓ |✓ | |✓  |
| &nbsp; |[MySQL](<../../05_Connectors_and_Data_Movement/connector_mysql/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Netezza](<../../05_Connectors_and_Data_Movement/connector_netezza/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle](<../../05_Connectors_and_Data_Movement/connector_oracle/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Phoenix](<../../05_Connectors_and_Data_Movement/connector_phoenix/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[PostgreSQL](<../../05_Connectors_and_Data_Movement/connector_postgresql/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Presto](<../../05_Connectors_and_Data_Movement/connector_presto/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[SAP Business Warehouse via Open Hub](<../../05_Connectors_and_Data_Movement/connector_sap_business_warehouse_open_hub/_index.md>) |✓ | | |✓  |
| &nbsp; |[SAP Business Warehouse via MDX](<../../05_Connectors_and_Data_Movement/connector_sap_business_warehouse/_index.md>) |✓ | | |✓  |
| &nbsp; |[SAP HANA](<../../05_Connectors_and_Data_Movement/connector_sap_hana/_index.md>) |✓ | Sink supported only with the [ODBC Connector and the SAP HANA ODBC driver](<../../05_Connectors_and_Data_Movement/connector_sap_hana/08_SAP_HANA_sink.md#sap-hana-sink>) | |✓  |
| &nbsp; |[SAP table](<../../05_Connectors_and_Data_Movement/connector_sap_table/_index.md>) |✓ | | |✓  |
| &nbsp; |[Snowflake](<../../05_Connectors_and_Data_Movement/connector_snowflake/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Spark](<../../05_Connectors_and_Data_Movement/connector_spark/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[SQL Server](<../../05_Connectors_and_Data_Movement/connector_sql_server/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Sybase](<../../05_Connectors_and_Data_Movement/connector_sybase/_index.md>) |✓ | | |✓  |
| &nbsp; |[Teradata](<../../05_Connectors_and_Data_Movement/connector_teradata/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Vertica](<../../05_Connectors_and_Data_Movement/connector_vertica/_index.md>) |✓ | |✓ |✓  |
| **NoSQL** |[Cassandra](<../../05_Connectors_and_Data_Movement/connector_cassandra/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Couchbase (Preview)](<../../05_Connectors_and_Data_Movement/connector_couchbase/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[MongoDB](<../../05_Connectors_and_Data_Movement/connector_mongodb/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[MongoDB Atlas](<../../05_Connectors_and_Data_Movement/connector_mongodb_atlas/_index.md>) |✓ |✓ |✓ |✓  |
| **File** |[Amazon S3](<../../05_Connectors_and_Data_Movement/connector_amazon_simple_storage_service/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Amazon S3 Compatible Storage](<../../05_Connectors_and_Data_Movement/connector_amazon_s3_compatible_storage/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[File system](<../../05_Connectors_and_Data_Movement/connector_file_system/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[FTP](<../../05_Connectors_and_Data_Movement/connector_ftp/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Google Cloud Storage](<../../05_Connectors_and_Data_Movement/connector_google_cloud_storage/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[HDFS](<../../05_Connectors_and_Data_Movement/connector_hdfs/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle Cloud Storage](<../../05_Connectors_and_Data_Movement/connector_oracle_cloud_storage/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[SFTP](<../../05_Connectors_and_Data_Movement/connector_sftp/_index.md>) |✓ |✓ |✓ |✓  |
| **Generic protocol** |[Generic HTTP](<../../05_Connectors_and_Data_Movement/connector_http/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Generic OData](<../../05_Connectors_and_Data_Movement/connector_odata/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Generic ODBC](<../../05_Connectors_and_Data_Movement/connector_odbc/_index.md>) |✓ |✓ | |✓  |
| &nbsp; |[Generic REST](<../../05_Connectors_and_Data_Movement/connector_rest/_index.md>) |✓ | ✓ |✓ |✓  |
| **Services and apps** |[Amazon Marketplace Web Service (Deprecated)](<../../05_Connectors_and_Data_Movement/connector_amazon_marketplace_web_service.md>) | | | |  |
| &nbsp; |[Concur (Preview)](<../../05_Connectors_and_Data_Movement/connector_concur/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Dataverse](<../../05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Dynamics 365](<../../05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Dynamics AX](<../../05_Connectors_and_Data_Movement/connector_dynamics_ax/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Dynamics CRM](<../../05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Google AdWords](<../../05_Connectors_and_Data_Movement/connector_google_adwords/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[HubSpot](<../../05_Connectors_and_Data_Movement/connector_hubspot/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Jira](<../../05_Connectors_and_Data_Movement/connector_jira/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Magento (Preview)](<../../05_Connectors_and_Data_Movement/connector_magento.md>) |✓ | |✓ |✓  |
| &nbsp; |[Marketo (Preview)](<../../05_Connectors_and_Data_Movement/connector_marketo.md>) |✓ | |✓ |✓  |
| &nbsp; |[Microsoft 365](<../../05_Connectors_and_Data_Movement/connector_office_365/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle Eloqua (Preview)](<../../05_Connectors_and_Data_Movement/connector_oracle_eloqua.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle Responsys (Preview)](<../../05_Connectors_and_Data_Movement/connector_oracle_responsys.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle Service Cloud (Preview)](<../../05_Connectors_and_Data_Movement/connector_oracle_service_cloud.md>) |✓ | |✓ |✓  |
| &nbsp; |[PayPal (Preview)](<../../05_Connectors_and_Data_Movement/connector_paypal.md>) |✓ | |✓ |✓  |
| &nbsp; |[QuickBooks (Preview)](<../../05_Connectors_and_Data_Movement/connector_quickbooks/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Salesforce](<../../05_Connectors_and_Data_Movement/connector_salesforce/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Salesforce Service Cloud](<../../05_Connectors_and_Data_Movement/connector_salesforce_service_cloud/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Salesforce Marketing Cloud](<../../05_Connectors_and_Data_Movement/connector_salesforce_marketing_cloud/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[SAP Cloud for Customer (C4C)](<../../05_Connectors_and_Data_Movement/connector_sap_cloud_for_customer/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[SAP ECC](<../../05_Connectors_and_Data_Movement/connector_sap_ecc/_index.md>) |✓ | |✓ |✓ |
| &nbsp; |[ServiceNow](<../../05_Connectors_and_Data_Movement/connector_servicenow/_index.md>) |✓ | |✓ |✓  |
|  |[SharePoint Online List](<../../05_Connectors_and_Data_Movement/connector_sharepoint_online_list/_index.md>) |✓ | |✓ |✓ |
| &nbsp; |[Shopify (Preview)](<../../05_Connectors_and_Data_Movement/connector_shopify/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Square (Preview)](<../../05_Connectors_and_Data_Movement/connector_square/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Web table (HTML table)](<../../05_Connectors_and_Data_Movement/connector_web_table/_index.md>) |✓ | | |✓  |
| &nbsp; |[Xero](<../../05_Connectors_and_Data_Movement/connector_xero/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Zoho (Preview)](<../../05_Connectors_and_Data_Movement/connector_zoho/_index.md>) |✓ | |✓ |✓  |

> **Note**
> If a connector is marked *Preview*, you can try it out and give us feedback. If you want to take a dependency on preview connectors in your solution, contact [Azure support](https://azure.microsoft.com/support/).
