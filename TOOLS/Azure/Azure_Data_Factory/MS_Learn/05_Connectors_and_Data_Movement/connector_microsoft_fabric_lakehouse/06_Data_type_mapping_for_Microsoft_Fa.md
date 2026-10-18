---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_microsoft_fabric_lakehouse/06_Data_type_mapping_for_Microsoft_Fa"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-lakehouse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Microsoft Fabric Lakehouse using Azure Data Factory or Azure Synapse Analytics - Data type mapping for Microsoft Fabric Lakehouse table

[← Copy activity properties](<05_Copy_activity_properties.md>) · [Delta Lake table support →](<07_Delta_Lake_table_support.md>) · section 6/8 of [Copy and transform data in Microsoft Fabric Lakehouse using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to copy and transform data in Microsoft Fabric Lakehouse using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-lakehouse](https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-lakehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When copying data from Microsoft Fabric Lakehouse table, the following mappings are used from Microsoft Fabric Lakehouse table data types to interim data types used by the service internally. See [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>) to learn about how copy activity maps the source schema and data type to the sink.

| Microsoft Fabric Lakehouse table data type | Interim service data type |
|---------------------|------------------|
| string              | String           |
| long                | Int64            |
| integer             | Int32            |
| short               | Int16            |
| byte                | SByte            |
| float               | Single           |
| double              | Double           |
| decimal             | Decimal          |
| boolean             | Boolean          |
| binary              | Byte array       |
| date                | Date             |
| timestamp           | DateTime         |

When copying data to Microsoft Fabric Lakehouse table, the following mappings are used from interim data types used by the service internally to supported delta sink data types.

| Interim service data type | Supported delta sink type |
|---------------------|------------------|
| Boolean          | boolean             |
| SByte            | byte                |
| Byte             | short               |
| Int16            | short               |
| UInt16           | integer             |
| Int32            | integer             |
| UInt32           | long                |
| Int64            | long                |
| UInt64           | decimal (20,0)      |
| Single           | float               |
| Double           | double              |
| GUID             | string              |
| Date             | date                |
| TimeSpan         | Not supported       |
| DateTime         | timestamp           |
| DateTimeOffset   | timestamp           |
| String           | string              |
| Byte array       | binary              |
| Decimal          | decimal             |
