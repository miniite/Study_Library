---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_google_bigquery_legacy/06_Data_type_mapping_for_Google_BigQu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-google-bigquery-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Google BigQuery V1 using Azure Data Factory or Synapse Analytics - Data type mapping for Google BigQuery V1

[← Copy activity properties](<05_Copy_activity_properties.md>) · [overview ↑](<_index.md>) · section 6/6 of [Copy data from Google BigQuery V1 using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to copy data from Google BigQuery V1 to supported sink data stores by using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-google-bigquery-legacy](https://learn.microsoft.com/en-us/azure/data-factory/connector-google-bigquery-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from Google BigQuery, the following mappings are used from Google BigQuery data types to interim data types within the service internally. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Google BigQuery data type | Service interim data type |
|---------------------------|------------------------------|
| JSON                      | String                      |
| STRING                    | String                      |
| BYTES                     | Byte array                  |
| INTEGER                   | Int64                       |
| FLOAT                     | Double                      |
| NUMERIC                   | String                      |
| BIGNUMERIC                | String                      |
| BOOLEAN                   | Boolean                     |
| TIMESTAMP                 | DateTime                    |
| DATE                      | DateTime                    |
| TIME                      | TimeSpan                    |
| DATETIME                  | DateTime                    |
| GEOGRAPHY                 | String                      |
| RECORD/STRUCT             | String                      |
| ARRAY                     | String                      |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
