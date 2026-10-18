---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_hive/08_Data_type_mapping_for_Hive"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-hive"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data from Hive using Azure Data Factory - Data type mapping for Hive

[← Mapping data flow properties](<07_Mapping_data_flow_properties.md>) · [Hive connector lifecycle and upgrade →](<09_Hive_connector_lifecycle_and_upgra.md>) · section 8/9 of [Copy and transform data from Hive using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn how to copy data from Hive to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-hive](https://learn.microsoft.com/en-us/azure/data-factory/connector-hive); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from and to Hive, the following interim data type mappings are used within the service. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Hive data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:--- |:--- |:--- |
| TINYINT | Sbyte | Int16 |
| SMALLINT | Int16 | Int16 |
| INT | Int32 | Int32 |
| BIGINT | Int32 | Int64 |
| BOOLEAN |Boolean | Boolean |
| FLOAT | Single | Single |
| DOUBLE  | Double | Double |
| DECIMAL | Decimal | Decimal <br>String (precision > 28) |
| STRING | String | String |
| VARCHAR | String | String |
| CHAR | String | String |
| TIMESTAMP |DateTimeOffset | DateTime |
| DATE | DateTime | DateTime |
| BINARY | Byte[] | Byte[] |
| ARRAY |  String | String |
| MAP |  String | String |
| STRUCT | String | String |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).
