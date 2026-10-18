---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_impala/06_Data_type_mapping_for_Impala"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-impala"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Impala using Azure Data Factory or Synapse Analytics - Data type mapping for Impala

[← Copy activity properties](<05_Copy_activity_properties.md>) · [Impala connector lifecycle and upgrade →](<07_Impala_connector_lifecycle_and_upg.md>) · section 6/7 of [Copy data from Impala using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to copy data from Impala to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-impala](https://learn.microsoft.com/en-us/azure/data-factory/connector-impala); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from and to Impala, the following interim data type mappings are used within the service. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Impala data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:--- |:--- |:--- |
| ARRAY        | String                   | String                 |
| BIGINT       | Int64                    | Int64                  |
| BOOLEAN      | Boolean                  | Boolean                |
| CHAR         | String                   | String                 |
| DATE         | DateTime                 | DateTime               |
| DECIMAL      | Decimal                  | Decimal                |
| DOUBLE       | Double                   | Double                 |
| FLOAT        | Single                   | Single                 |
| INT          | Int32                    | Int32                  |
| MAP          | String                   | String                 |
| SMALLINT     | Int16                    | Int16                  |
| STRING       | String                   | String                 |
| STRUCT       | String                   | String                 |
| TIMESTAMP    | DateTimeOffset           | DateTime               |
| TINYINT      | SByte                    | Int16                  |
| VARCHAR      | String                   | String                 |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).
