---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_sql_managed_instance"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-managed-instance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure SQL Managed Instance using Azure Data Factory or Synapse Analytics

**Learn page, split into 13 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-managed-instance)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy and transform data in Azure SQL Managed Instance using Azure Data Factory or Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-managed-instance](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-managed-instance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use Copy Activity to copy data from and to Azure SQL Managed Instance, and use Data Flow to transform data in Azure SQL Managed Instance. To learn more, read the introductory articles for [Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>) and [Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is).

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Azure SQL Managed Instance connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-azure-sql-managed-instance-overview).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Create a linked service to an Azure SQL Managed instance using UI](<03_Create_a_linked_service_to_an_Azur.md>)
4. [Linked service properties](<04_Linked_service_properties.md>)
5. [Dataset properties](<05_Dataset_properties.md>)
6. [Copy activity properties](<06_Copy_activity_properties.md>)
7. [Parallel copy from SQL MI](<07_Parallel_copy_from_SQL_MI.md>)
8. [Best practice for loading data into SQL Managed Instance](<08_Best_practice_for_loading_data_int.md>)
9. [Invoke a stored procedure from a SQL sink](<09_Invoke_a_stored_procedure_from_a_S.md>)
10. [Mapping data flow properties](<10_Mapping_data_flow_properties.md>)
11. [Data type mapping for SQL Managed Instance](<11_Data_type_mapping_for_SQL_Managed.md>)
12. [Using Always Encrypted](<12_Using_Always_Encrypted.md>)
13. [Native change data capture](<13_Native_change_data_capture.md>)
