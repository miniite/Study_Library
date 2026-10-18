---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_hubspot/06_Data_type_mapping_for_HubSpot"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-hubspot"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from HubSpot using Azure Data Factory or Synapse Analytics - Data type mapping for HubSpot

[← Copy activity properties](<05_Copy_activity_properties.md>) · [HubSpot connector lifecycle and upgrade →](<07_HubSpot_connector_lifecycle_and_up.md>) · section 6/7 of [Copy data from HubSpot using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to copy data from HubSpot to supported sink data stores by using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-hubspot](https://learn.microsoft.com/en-us/azure/data-factory/connector-hubspot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from HubSpot, the following mappings apply from HubSpot's data types to the internal data types used by the service. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| HubSpot data type    | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|---------------------|-------------------------------------------------------|---------------------------------------------|
| bool                | Boolean                                               | Boolean                                     |
| boolean             | Boolean                                               | Boolean                                     |
| enumeration         | String                                                | String                                      |
| string              | String                                                | String                                      |
| object_coordinates  | String                                                | String                                      |
| phone_number        | String                                                | String                                      |
| json                | String                                                | String                                      |
| date                | DateTime                                                   | Not supported.                                         |
| datetime            | DateTime                                              | DateTime                                    |
| number              | Decimal                                               | Decimal                                     |
| integer             | Integer                                               | Integer                                     |
| object              | String                                                | Not supported.                                         |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).
