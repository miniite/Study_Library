---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_shopify/06_Data_type_mapping_for_Shopify"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-shopify"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Shopify using Azure Data Factory or Synapse Analytics - Data type mapping for Shopify

[← Copy activity properties](<05_Copy_activity_properties.md>) · [Shopify connector lifecycle and upgrade →](<07_Shopify_connector_lifecycle_and_up.md>) · section 6/7 of [Copy data from Shopify using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to copy data from Shopify to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-shopify](https://learn.microsoft.com/en-us/azure/data-factory/connector-shopify); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from Shopify, the following mappings apply from Shopify's data types to the internal data types used by the service. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Shopify data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|------------------|----------------------------------|----------------------|
| Boolean          | Boolean                          | Boolean              |
| Int              | Int                              | Int                  |
| UnsignedInt64    | UInt64                           | UInt64               |
| Decimal          | Decimal                          | Decimal              |
| Float            | Double                           | Double               |
| String           | String                           | String               |
| Date             | Date                             | Date                 |
| DateTime         | DateTime                         | DateTime             |
| ID               | String                           | String               |
| URL              | String                           | String               |
| CountryCode      | String                           | String               |
| Other custom datatypes | String                     | String               |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).
