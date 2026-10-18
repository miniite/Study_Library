---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_amazon_redshift/08_Data_type_mapping_for_Amazon_Redsh"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-redshift"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Amazon Redshift using Azure Data Factory or Synapse Analytics - Data type mapping for Amazon Redshift

[← Use UNLOAD to copy data from Amazon Redshift](<07_Use_UNLOAD_to_copy_data_from_Amazo.md>) · [Amazon Redshift connector lifecycle and upgrade →](<09_Amazon_Redshift_connector_lifecycl.md>) · section 8/9 of [Copy data from Amazon Redshift using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn how to copy data from Amazon Redshift to supported sink data stores using Azure Data Factory or Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-redshift](https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-redshift); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from Amazon Redshift, the following mappings apply from Amazon Redshift's data types to the internal data types used by the service. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Amazon Redshift data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:--- |:--- |:--- |
| BIGINT |Int64 |Int64 |
| BOOLEAN |Boolean |String |
| CHAR |String |String |
| DATE |DateTime |DateTime |
| DECIMAL  (Precision <= 28) |Decimal |Decimal |
| DECIMAL (Precision > 28) |String |String |
| DOUBLE PRECISION |Double |Double |
| INTEGER |Int32 |Int32 |
| REAL |Single |Single |
| SMALLINT |Int16 |Int16 |
| TEXT |String |String |
| TIMESTAMP |DateTime |DateTime |
| VARCHAR |String |String |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).
