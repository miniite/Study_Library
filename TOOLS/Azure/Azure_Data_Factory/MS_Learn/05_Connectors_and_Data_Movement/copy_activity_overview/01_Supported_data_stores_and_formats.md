---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy activity in Azure Data Factory and Azure Synapse Analytics - Supported data stores and formats

[← overview](<_index.md>) · [Supported regions →](<02_Supported_regions.md>) · section 1/6 of [Copy activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about the Copy activity in Azure Data Factory and Azure Synapse Analytics. You can use it to copy data from a supported source data store to a supported sink data store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-overview](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Category | Data store | Supported as a source | Supported as a sink | Supported by [Azure IR](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/02_Azure_integration_runtime.md#azure-integration-runtime>) | Supported by [self-hosted IR](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/03_Self_hosted_integration_runtime.md#self-hosted-integration-runtime>) |
|:--- |:--- |:--- |:--- |:--- |:--- |
| **Azure** |[Azure Blob storage](<../connector_azure_blob_storage/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure AI Search index](<../connector_azure_search/_index.md>) | |✓ |✓ |✓  |
| &nbsp; |[Azure Cosmos DB for NoSQL](<../connector_azure_cosmos_db/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Cosmos DB for MongoDB](<../connector_azure_cosmos_db_mongodb_api/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Data Explorer](<../connector_azure_data_explorer/_index.md>) |✓ |✓ |✓ |✓ |
| &nbsp; |[Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Database for MariaDB](<../connector_azure_database_for_mariadb/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Azure Database for MySQL](<../connector_azure_database_for_mysql/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Database for PostgreSQL](<../connector_azure_database_for_postgresql/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Databricks Delta Lake](<../connector_azure_databricks_delta_lake/_index.md>) |✓ |✓ |✓ |✓ |
| &nbsp; |[Azure Files](<../connector_azure_file_storage/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure SQL Database](<../connector_azure_sql_database/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Synapse Analytics](<../connector_azure_sql_data_warehouse/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Azure Table storage](<../connector_azure_table_storage/_index.md>) |✓ |✓ |✓ |✓  |
| **Database** |[Amazon RDS for Oracle](<../connector_amazon_rds_for_oracle/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Amazon RDS for SQL Server](<../connector_amazon_rds_for_sql_server/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Amazon Redshift](<../connector_amazon_redshift/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[DB2](<../connector_db2/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Drill](<../connector_drill/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Google BigQuery](<../connector_google_bigquery/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Greenplum](<../connector_greenplum/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[HBase](<../connector_hbase/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Hive](<../connector_hive/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Apache Impala](<../connector_impala/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Informix](<../connector_informix/_index.md>) |✓ |✓ | |✓  |
| &nbsp; |[MariaDB](<../connector_mariadb/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Microsoft Access](<../connector_microsoft_access/_index.md>) |✓ |✓ | |✓  |
| &nbsp; |[MySQL](<../connector_mysql/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Netezza](<../connector_netezza/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle](<../connector_oracle/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Phoenix](<../connector_phoenix/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[PostgreSQL](<../connector_postgresql/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Presto](<../connector_presto/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[SAP Business Warehouse via Open Hub](<../connector_sap_business_warehouse_open_hub/_index.md>) |✓ | | |✓  |
| &nbsp; |[SAP Business Warehouse via MDX](<../connector_sap_business_warehouse/_index.md>) |✓ | | |✓  |
| &nbsp; |[SAP HANA](<../connector_sap_hana/_index.md>) |✓ | Sink supported only with the [ODBC Connector and the SAP HANA ODBC driver](<../connector_sap_hana/08_SAP_HANA_sink.md#sap-hana-sink>) | |✓  |
| &nbsp; |[SAP table](<../connector_sap_table/_index.md>) |✓ | | |✓  |
| &nbsp; |[Snowflake](<../connector_snowflake/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Spark](<../connector_spark/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[SQL Server](<../connector_sql_server/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Sybase](<../connector_sybase/_index.md>) |✓ | | |✓  |
| &nbsp; |[Teradata](<../connector_teradata/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Vertica](<../connector_vertica/_index.md>) |✓ | |✓ |✓  |
| **NoSQL** |[Cassandra](<../connector_cassandra/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Couchbase (Preview)](<../connector_couchbase/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[MongoDB](<../connector_mongodb/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[MongoDB Atlas](<../connector_mongodb_atlas/_index.md>) |✓ |✓ |✓ |✓  |
| **File** |[Amazon S3](<../connector_amazon_simple_storage_service/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Amazon S3 Compatible Storage](<../connector_amazon_s3_compatible_storage/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[File system](<../connector_file_system/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[FTP](<../connector_ftp/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Google Cloud Storage](<../connector_google_cloud_storage/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[HDFS](<../connector_hdfs/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle Cloud Storage](<../connector_oracle_cloud_storage/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[SFTP](<../connector_sftp/_index.md>) |✓ |✓ |✓ |✓  |
| **Generic protocol** |[Generic HTTP](<../connector_http/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Generic OData](<../connector_odata/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Generic ODBC](<../connector_odbc/_index.md>) |✓ |✓ | |✓  |
| &nbsp; |[Generic REST](<../connector_rest/_index.md>) |✓ | ✓ |✓ |✓  |
| **Services and apps** |[Amazon Marketplace Web Service (Deprecated)](<../connector_amazon_marketplace_web_service.md>) | | | |  |
| &nbsp; |[Concur (Preview)](<../connector_concur/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Dataverse](<../connector_dynamics_crm_office_365/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Dynamics 365](<../connector_dynamics_crm_office_365/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Dynamics AX](<../connector_dynamics_ax/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Dynamics CRM](<../connector_dynamics_crm_office_365/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Google AdWords](<../connector_google_adwords/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[HubSpot](<../connector_hubspot/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Jira](<../connector_jira/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Magento (Preview)](<../connector_magento.md>) |✓ | |✓ |✓  |
| &nbsp; |[Marketo (Preview)](<../connector_marketo.md>) |✓ | |✓ |✓  |
| &nbsp; |[Microsoft 365](<../connector_office_365/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle Eloqua (Preview)](<../connector_oracle_eloqua.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle Responsys (Preview)](<../connector_oracle_responsys.md>) |✓ | |✓ |✓  |
| &nbsp; |[Oracle Service Cloud (Preview)](<../connector_oracle_service_cloud.md>) |✓ | |✓ |✓  |
| &nbsp; |[PayPal (Preview)](<../connector_paypal.md>) |✓ | |✓ |✓  |
| &nbsp; |[QuickBooks (Preview)](<../connector_quickbooks/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Salesforce](<../connector_salesforce/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Salesforce Service Cloud](<../connector_salesforce_service_cloud/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[Salesforce Marketing Cloud](<../connector_salesforce_marketing_cloud/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[SAP Cloud for Customer (C4C)](<../connector_sap_cloud_for_customer/_index.md>) |✓ |✓ |✓ |✓  |
| &nbsp; |[SAP ECC](<../connector_sap_ecc/_index.md>) |✓ | |✓ |✓ |
| &nbsp; |[ServiceNow](<../connector_servicenow/_index.md>) |✓ | |✓ |✓  |
|  |[SharePoint Online List](<../connector_sharepoint_online_list/_index.md>) |✓ | |✓ |✓ |
| &nbsp; |[Shopify (Preview)](<../connector_shopify/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Square (Preview)](<../connector_square/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Web table (HTML table)](<../connector_web_table/_index.md>) |✓ | | |✓  |
| &nbsp; |[Xero](<../connector_xero/_index.md>) |✓ | |✓ |✓  |
| &nbsp; |[Zoho (Preview)](<../connector_zoho/_index.md>) |✓ | |✓ |✓  |

> **Note**
> If a connector is marked *Preview*, you can try it out and give us feedback. If you want to take a dependency on preview connectors in your solution, contact [Azure support](https://azure.microsoft.com/support/).

### Supported file formats

Azure Data Factory supports the following file formats. Refer to each article for format-based settings.

- [Avro format](<../format_avro/_index.md>)
- [Binary format](<../format_binary/_index.md>)
- [Delimited text format](<../format_delimited_text/_index.md>)
- [Excel format](<../format_excel/_index.md>)
- [Iceberg format](<../format_iceberg.md>) (only for Azure Data Lake Storage Gen2)
- [JSON format](<../format_json/_index.md>)
- [ORC format](<../format_orc/_index.md>)
- [Parquet format](<../format_parquet/_index.md>)
- [XML format](<../format_xml/_index.md>)

You can use the Copy activity to copy files as-is between two file-based data stores, in which case the data is copied efficiently without any serialization or deserialization. In addition, you can also parse or generate files of a given format, for example, you can perform the following:

* Copy data from a SQL Server database and write to Azure Data Lake Storage Gen2 in Parquet format.
* Copy files in text (CSV) format from an on-premises file system and write to Azure Blob storage in Avro format.
* Copy zipped files from an on-premises file system, decompress them on-the-fly, and write extracted files to Azure Data Lake Storage Gen2.
* Copy data in Gzip compressed-text (CSV) format from Azure Blob storage and write it to Azure SQL Database.
* Many more activities that require serialization/deserialization or compression/decompression.
