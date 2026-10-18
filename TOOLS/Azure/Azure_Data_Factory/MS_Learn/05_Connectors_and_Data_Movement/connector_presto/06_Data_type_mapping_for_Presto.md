---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_presto/06_Data_type_mapping_for_Presto"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-presto"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Presto using Azure Data Factory or Synapse Analytics - Data type mapping for Presto

[← Copy activity properties](<05_Copy_activity_properties.md>) · [Differences between Presto connector version 2.0 and version 1.0 →](<07_Differences_between_Presto_connect.md>) · section 6/7 of [Copy data from Presto using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to copy data from Presto to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-presto](https://learn.microsoft.com/en-us/azure/data-factory/connector-presto); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from Presto, the following mappings apply from Presto's data types to the internal data types used by the service. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Presto data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:--- |:--- |:--- |
| ARRAY | String | String |
| BIGINT | Int64 | Int64 |
| BOOLEAN | Boolean | Boolean |
| CHAR | String | String |
| DATE | Date | Datetime |
| DECIMAL (Precision < 28) | Decimal | Decimal |
| DECIMAL (Precision >= 28) | Decimal | String |
| DOUBLE | Double | Double |
| INTEGER | Int32 | Int32 |
| INTERVAL_DAY_TO_SECOND | TimeSpan | Not supported. |
| INTERVAL_YEAR_TO_MONTH | String | Not supported. |
| IPADDRESS | String | Not supported. |
| JSON | String | String |
| MAP | String | String |
| REAL | Single | Single |
| ROW | String | String |
| SMALLINT | Int16 | Int16 |
| TIME | Time | TimeSpan |
| TIME_WITH_TIME_ZONE | String | String |
| TIMESTAMP | Datetime | Datetime |
| TIMESTAMPWITHTIMEZONE | Datetimeoffset | Not supported. |
| TINYINT | SByte | Int16 |
| UUID | Guid | Not supported. |
| VARBINARY | Byte[] | Byte[] |
| VARCHAR | String | String |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Upgrade the Presto connector

Here are steps that help you upgrade the Presto connector:

1. In **Edit linked service** page, select version 2.0 and configure the linked service by referring to [linked service version 2.0 properties](#version-20).

2. The data type mapping for the Presto linked service version 2.0 is different from that for the version 1.0. To learn the latest data type mapping, see [Data type mapping for Presto](#data-type-mapping-for-presto).
