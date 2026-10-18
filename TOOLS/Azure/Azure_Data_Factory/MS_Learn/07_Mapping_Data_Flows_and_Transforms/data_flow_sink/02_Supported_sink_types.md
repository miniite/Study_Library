---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_sink/02_Supported_sink_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-sink"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sink transformation in mapping data flow - Supported sink types

[← Inline datasets](<01_Inline_datasets.md>) · [Sink settings →](<03_Sink_settings.md>) · section 2/6 of [Sink transformation in mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to configure a sink transformation in mapping data flow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-sink](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-sink); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Mapping data flow follows an extract, load, and transform (ELT) approach and works with *staging* datasets that are all in Azure. Currently, the following datasets can be used in a sink transformation.

>**Tip**
>Your sink can be a different format than your source. This is one step of how you can transform from one format to another. For example, from a CSV to a Parquet sink. You might need to make some transformations in your data flow between source and sink for this to work correctly. (For example, Parquet has more specific header requirements than CSV.)

| Connector | Format | Dataset/inline |
| --------- | ------ | -------------- |
| [Azure Blob Storage](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/18_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | [Avro](<../../05_Connectors_and_Data_Movement/format_avro/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br>[Delimited text](<../../05_Connectors_and_Data_Movement/format_delimited_text/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br>[Delta](<../../05_Connectors_and_Data_Movement/format_delta.md>) <br>[JSON](<../../05_Connectors_and_Data_Movement/format_json/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br/>[ORC](<../../05_Connectors_and_Data_Movement/format_orc/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)<br>[Parquet](<../../05_Connectors_and_Data_Movement/format_parquet/04_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | ✓/✓ <br>✓/✓ <br>-/✓ <br>✓/✓ <br>✓/✓<br>✓/✓ |
| [Azure Cosmos DB for NoSQL](<../../05_Connectors_and_Data_Movement/connector_azure_cosmos_db/06_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | | ✓/- |
| [Azure Data Lake Storage Gen1](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/13_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | [Avro](<../../05_Connectors_and_Data_Movement/format_avro/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br>[Delimited text](<../../05_Connectors_and_Data_Movement/format_delimited_text/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br>[JSON](<../../05_Connectors_and_Data_Movement/format_json/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br/>[ORC](<../../05_Connectors_and_Data_Movement/format_orc/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)<br/>[Parquet](<../../05_Connectors_and_Data_Movement/format_parquet/04_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | ✓/- <br>✓/- <br>✓/- <br>✓/✓<br>✓/- |
| [Azure Data Lake Storage Gen2](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/17_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | [Avro](<../../05_Connectors_and_Data_Movement/format_avro/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br/>[Common Data Model](<../../05_Connectors_and_Data_Movement/format_common_data_model.md#sink-properties>)<br>[Delimited text](<../../05_Connectors_and_Data_Movement/format_delimited_text/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br>[Delta](<../../05_Connectors_and_Data_Movement/format_delta.md>) <br>[JSON](<../../05_Connectors_and_Data_Movement/format_json/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br/>[ORC](<../../05_Connectors_and_Data_Movement/format_orc/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)<br/>[Parquet](<../../05_Connectors_and_Data_Movement/format_parquet/04_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | ✓/✓ <br>-/✓ <br>✓/✓ <br>-/✓ <br>✓/✓<br>✓/✓ <br>✓/✓ |
| [Azure Database for MySQL](<../../05_Connectors_and_Data_Movement/connector_azure_database_for_mysql/_index.md>) |  | ✓/✓ |
| [Azure Database for PostgreSQL](<../../05_Connectors_and_Data_Movement/connector_azure_database_for_postgresql/_index.md>) |  | ✓/✓ |
| [Azure Data Explorer](<../../05_Connectors_and_Data_Movement/connector_azure_data_explorer/_index.md>) |  | ✓/✓ |
| [Azure SQL Database](<../../05_Connectors_and_Data_Movement/connector_azure_sql_database/09_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | | ✓/✓ |
| [Azure SQL Managed Instance](<../../05_Connectors_and_Data_Movement/connector_azure_sql_managed_instance/10_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | | ✓/- |
| [Azure Synapse Analytics](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/13_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | | ✓/- |
| [Dataverse](<../../05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/11_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | | ✓/✓ |
| [Dynamics 365](<../../05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/11_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | | ✓/✓ |
| [Dynamics CRM](<../../05_Connectors_and_Data_Movement/connector_dynamics_crm_office_365/11_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | | ✓/✓ |
| [Fabric Lakehouse](<../../05_Connectors_and_Data_Movement/connector_microsoft_fabric_lakehouse/08_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | | ✓/✓ |
| [SFTP](<../../05_Connectors_and_Data_Movement/connector_sftp/11_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | [Avro](<../../05_Connectors_and_Data_Movement/format_avro/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br>[Delimited text](<../../05_Connectors_and_Data_Movement/format_delimited_text/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br>[JSON](<../../05_Connectors_and_Data_Movement/format_json/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>) <br/>[ORC](<../../05_Connectors_and_Data_Movement/format_orc/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>)<br>[Parquet](<../../05_Connectors_and_Data_Movement/format_parquet/04_Mapping_data_flow_properties.md#mapping-data-flow-properties>) | ✓/✓ <br>✓/✓ <br>✓/✓ <br>✓/✓<br>✓/✓|
| [Snowflake](<../../05_Connectors_and_Data_Movement/connector_snowflake/_index.md>) | | ✓/✓ |
| [SQL Server](<../../05_Connectors_and_Data_Movement/connector_sql_server/_index.md>) | | ✓/✓ |

Settings  specific to these connectors are located on the **Settings** tab. Information and data flow script examples on these settings are located in the connector documentation.

The service has access to more than [90 native connectors](<../../05_Connectors_and_Data_Movement/connector_overview/_index.md>). To write data to those other sources from your data flow, use the Copy Activity to load that data from a supported sink.
