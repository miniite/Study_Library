---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_snowflake_legacy/08_Data_type_mapping_for_Snowflake_V1"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Snowflake V1 using Azure Data Factory or Azure Synapse Analytics - Data type mapping for Snowflake V1

[← Mapping data flow properties](<07_Mapping_data_flow_properties.md>) · [overview ↑](<_index.md>) · section 8/8 of [Copy and transform data in Snowflake V1 using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to copy and transform data in Snowflake V1 using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake-legacy](https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from Snowflake, the following mappings are used from Snowflake data types to interim data types within the service internally. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Snowflake data type      | Service interim data type |
|--------------------|---------------------------------------------|
| NUMBER (p,0)       | Int64                                       |
| NUMBER (p,s where s>0) | Decimal                                 |
| FLOAT              | Double                                      |
| VARCHAR            | String                                      |
| CHAR               | String                                      |
| BINARY             | Byte[]                                      |
| BOOLEAN            | Boolean                                     |
| DATE               | DateTime                                    |
| TIME               | TimeSpan                                    |
| TIMESTAMP_LTZ      | DateTime                                    |
| TIMESTAMP_NTZ      | DateTime                                    |
| TIMESTAMP_TZ       | DateTime                                    |
| VARIANT            | String                                      |
| OBJECT             | String                                      |
| ARRAY              | String                                      |

## Lookup activity properties

For more information about the properties, see [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Related content

For a list of data stores supported as sources and sinks by Copy activity, see [supported data stores and formats](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
