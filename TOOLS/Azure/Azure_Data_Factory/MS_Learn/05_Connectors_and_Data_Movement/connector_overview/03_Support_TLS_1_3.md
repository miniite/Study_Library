---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_overview/03_Support_TLS_1_3"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory and Azure Synapse Analytics connector overview - Support TLS 1.3

[← Integrate with more data stores](<02_Integrate_with_more_data_stores.md>) · [overview ↑](<_index.md>) · section 3/3 of [Azure Data Factory and Azure Synapse Analytics connector overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn the supported connectors in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-overview](https://learn.microsoft.com/en-us/azure/data-factory/connector-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Transport Layer Security (TLS) is a widely adopted security protocol that's designed to secure connections and communications between servers and clients. In Azure App Service, you can use TLS and Secure Sockets Layer (SSL) certificates to help secure incoming requests in your web apps. TLS 1.3 is the latest and most secure version. For more information, see this [article](https://learn.microsoft.com/en-us/azure/app-service/overview-tls). The following connectors support TLS 1.3 for Copy activity:
 
- [Amazon RDS for SQL Server (version 2.0)](<../connector_amazon_rds_for_sql_server/_index.md>)
- [Azure Data Explorer](<../connector_azure_data_explorer/_index.md>)
- [Azure Database for PostgreSQL (version 2.0)](<../connector_azure_database_for_postgresql/_index.md>)
- [Azure File Storage](<../connector_azure_file_storage/_index.md>)
- [Azure SQL Database (version 2.0)](<../connector_azure_sql_database/_index.md>)
- [Azure SQL Managed Instance (version 2.0)](<../connector_azure_sql_managed_instance/_index.md>)
- [Azure Synapse Analytics (version 2.0)](<../connector_azure_sql_data_warehouse/_index.md>)
- [Azure Table Storage](<../connector_azure_table_storage/_index.md>)
- [DB2](<../connector_db2/_index.md>)
- [Oracle (version 2.0)](<../connector_oracle/_index.md>)
- [PostgreSQL V2](<../connector_postgresql/_index.md>)
- [Snowflake V2](<../connector_snowflake/_index.md>)
- [SQL Server (version 2.0)](<../connector_sql_server/_index.md>)

## Related content

- [Copy activity](<../copy_activity_overview/_index.md>)
- [Mapping Data Flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>)
- [Lookup Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)
- [Get Metadata Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>)
- [Delete Activity](<../delete_activity/_index.md>)
