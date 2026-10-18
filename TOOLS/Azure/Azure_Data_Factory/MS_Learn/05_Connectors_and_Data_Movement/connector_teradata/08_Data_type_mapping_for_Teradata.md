---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_teradata/08_Data_type_mapping_for_Teradata"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-teradata"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Teradata Vantage using Azure Data Factory and Synapse Analytics - Data type mapping for Teradata

[← Parallel copy from Teradata](<07_Parallel_copy_from_Teradata.md>) · [Differences between Teradata connector version 2.0 and version 1.0 →](<09_Differences_between_Teradata_conne.md>) · section 8/9 of [Copy data from Teradata Vantage using Azure Data Factory and Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - The Teradata Connector in Azure Data Factory and Synapse Analytics lets you copy data from a Teradata Vantage to supported sink data stores.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-teradata](https://learn.microsoft.com/en-us/azure/data-factory/connector-teradata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from Teradata, the following mappings apply from Teradata's data types to the internal data types used by the service. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

| Teradata data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:--- |:--- |:--- |
| BigInt | Int64 | Int64 | 
| Blob | Byte[] | Byte[] | 
| Byte | Byte[] | Byte[] | 
| ByteInt | Int16 | Int16 | 
| Char | String | String | 
| Clob | String | String | 
| Date | Date | DateTime | 
| Decimal |  Decimal   | Decimal | 
| Double | Double | Double | 
| Graphic | String | Not supported. Apply explicit cast in source query. | 
| Integer | Int32 | Int32 | 
| Interval Day  | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Day To Hour | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Day To Minute | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Day To Second | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Hour | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Hour To Minute | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Hour To Second | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Minute | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Minute To Second | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Month | String | Not supported. Apply explicit cast in source query. | 
| Interval Second | TimeSpan | Not supported. Apply explicit cast in source query. | 
| Interval Year | String | Not supported. Apply explicit cast in source query. | 
| Interval Year To Month | String | Not supported. Apply explicit cast in source query. | 
| Number | Double | Double | 
| Period (Date) | String | Not supported. Apply explicit cast in source query. | 
| Period (Time) | String | Not supported. Apply explicit cast in source query. | 
| Period (Time With Time Zone) | String | Not supported. Apply explicit cast in source query. | 
| Period (Timestamp) | String | Not supported. Apply explicit cast in source query. | 
| Period (Timestamp With Time Zone) | String | Not supported. Apply explicit cast in source query. | 
| SmallInt | Int16 | Int16 | 
| Time | Time | TimeSpan | 
| Time With Time Zone | String   | TimeSpan | 
| Timestamp | DateTime | DateTime | 
| Timestamp With Time Zone | DateTimeOffset | DateTime | 
| VarByte | Byte[] | Byte[] | 
| VarChar | String | String | 
| VarGraphic | String | Not supported. Apply explicit cast in source query. | 
| Xml | String | Not supported. Apply explicit cast in source query. |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Upgrade the Teradata connector

Here are steps that help you upgrade the Teradata connector:

1. In **Edit linked service** page, select 2.0 version and configure the linked service by referring to [linked service version 2.0 properties](#version-20).

2. The data type mapping for the Teradata linked service version 2.0 is different from that for the version 1.0. To learn the latest data type mapping, see [Data type mapping for Teradata](#data-type-mapping-for-teradata).
