---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/format_parquet/05_Data_type_mapping_for_Parquet"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/format-parquet"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parquet format in Azure Data Factory and Azure Synapse Analytics - Data type mapping for Parquet

[← Mapping data flow properties](<04_Mapping_data_flow_properties.md>) · [overview ↑](<_index.md>) · section 5/5 of [Parquet format in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - This topic describes how to deal with Parquet format in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/format-parquet](https://learn.microsoft.com/en-us/azure/data-factory/format-parquet); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When reading data from the source connector in Parquet format, the following mappings are used from Parquet data types to interim data types used by the service internally.

| Parquet type                  | Interim service data type |
|-------------------------------|---------------------------|
| BOOLEAN                       | Boolean              |
| INT_8                         | SByte                |
| INT_16                        | Int16                |
| INT_32                        | Int32                |
| INT_64                        | Int64                |
| INT96                         | DateTime             |
| UINT_8                        | Byte                 |
| UINT_16                       | UInt16               |
| UINT_32                       | UInt32               |
| UINT_64                       | UInt64               |
| DECIMAL                       | Decimal              |
| FLOAT                         | Single               |
| DOUBLE                        | Double               |
| DATE                          | Date                 |
| TIME_MILLIS                   | TimeSpan             |
| TIME_MICROS                   | Int64                | 
| TIMESTAMP_MILLIS              | DateTime             |
| TIMESTAMP_MICROS              | Int64                |
| STRING                        | String               |
| UTF8                          | String               |
| ENUM                          | Byte array           |
| UUID                          | Byte array           |
| JSON                          | Byte array           |
| BSON                          | Byte array           |
| BINARY                        | Byte array           |
| FIXED_LEN_BYTE_ARRAY          | Byte array           |

When writing data to the sink connector in Parquet format, the following mappings are used from interim data types used by the service internally to Parquet data types.

| Interim service data type | Parquet type |
|----------------------|---------------------|
| Boolean              | BOOLEAN             |
| SByte                | INT_8               |
| Int16                | INT_32              |
| Int32                | INT_32              |
| Int64                | INT_64              |
| Byte                 | INT_32              |
| UInt16               | INT_32              |
| UInt32               | INT_64              |
| UInt64               | DECIMAL             |
| Decimal              | DECIMAL             |
| Single               | FLOAT               |
| Double               | DOUBLE              |
| Date                 | DATE                |
| DateTime             | INT96               |
| DateTimeOffset       | INT96               |
| TimeSpan             | INT96               |
| String               | UTF8                |
| GUID                 | UTF8                |
| Byte array           | BINARY              |

To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

Parquet complex data types (e.g. MAP, LIST, STRUCT) are currently supported only in Data Flows, not in Copy Activity. To use complex types in data flows, do not import the file schema in the dataset, leaving schema blank in the dataset. Then, in the Source transformation, import the projection.

## Related content

- [Copy activity overview](<../copy_activity_overview/_index.md>)
- [Mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>)
- [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)
- [GetMetadata activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>)
