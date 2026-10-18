---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_snowflake/08_Data_type_mapping_for_Snowflake_V2"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Snowflake V2 using Azure Data Factory or Azure Synapse Analytics - Data type mapping for Snowflake V2

[← Mapping data flow properties](<07_Mapping_data_flow_properties.md>) · [Snowflake connector lifecycle and upgrade →](<09_Snowflake_connector_lifecycle_and.md>) · section 8/9 of [Copy and transform data in Snowflake V2 using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn how to copy and transform data in Snowflake V2 using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake](https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from Snowflake, the following mappings are used from Snowflake data types to interim data types within the service internally. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Snowflake data type    | Service interim data type |
|--------------------|---------------------------------------------|
| NUMBER (p,0)       | Decimal                                  |
| NUMBER (p,s where s>0) | Decimal                              |
| FLOAT              | Double                                      |
| VARCHAR            | String                                      |
| CHAR               | String                                      |
| BINARY             | Byte[]                                      |
| BOOLEAN            | Boolean                                     |
| DATE               | DateTime                                    |
| TIME               | TimeSpan                                    |
| TIMESTAMP_LTZ      | DateTimeOffset                              |
| TIMESTAMP_NTZ      | DateTimeOffset                              |
| TIMESTAMP_TZ       | DateTimeOffset                              |
| VARIANT            | String                                      |
| OBJECT             | String                                      |
| ARRAY              | String                                      |

## Lookup activity properties

For more information about the properties, see [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).
