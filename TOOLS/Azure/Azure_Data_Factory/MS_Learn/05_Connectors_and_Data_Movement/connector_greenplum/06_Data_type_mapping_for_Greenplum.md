---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_greenplum/06_Data_type_mapping_for_Greenplum"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-greenplum"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Greenplum using Azure Data Factory or Synapse Analytics - Data type mapping for Greenplum

[← Copy activity properties](<05_Copy_activity_properties.md>) · [overview ↑](<_index.md>) · section 6/6 of [Copy data from Greenplum using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to copy data from Greenplum to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-greenplum](https://learn.microsoft.com/en-us/azure/data-factory/connector-greenplum); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data from Greenplum, the following mappings apply from Greenplum's data types to the internal data types used by the service. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>).

|Greenplum data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:---|:---|:---|
|SmallInt|Int16|Int16|
|Integer|Int32|Int32|
|BigInt|Int64|Int64|
|Decimal (Precision <= 28)|Decimal|Decimal|
|Decimal (Precision > 28)|Decimal |String|
|Numeric|Decimal|Decimal|
|Real|Single|Single|
|Double|Double|Double|
|SmallSerial|Int16|Int16|
|Serial|Int32|Int32|
|BigSerial|Int64|Int64|
|Money|Decimal|String|
|Char|String|String|
|Varchar|String|String|
|Text|String|String|
|Bytea|Byte[]|Byte[]|
|Timestamp|DateTime|DateTime|
|Timestamp with time zone|DateTimeOffset|String|
|Date|Date|DateTime|
|Time|TimeSpan|TimeSpan|
|Time with time zone|DateTimeOffset|String|
|Interval|TimeSpan|String|
|Boolean|Boolean|Boolean|
|Point|String|String|
|Line|String|String|
|Iseg|String|String|
|Box|String|String|
|Path|String|String|
|Polygon|String|String|
|Circle|String|String|
|Cidr|String|String|
|Inet|String|String|
|Macaddr|String|String|
|Macaddr8|String|String|
|Tsvector|String|String|
|Tsquery|String|String|
|UUID|Guid|Guid|
|Json|String|String|
|Jsonb|String|String|
|Array|String|String|
|Bit|Byte[]|Byte[]|
|Bit varying|Byte[]|Byte[]|
|XML|String|String|
|IntArray|String|String|
|TextArray|String|String|
|NumericArray|String|String|
|DateArray|String|String|
|Range|String|String|
|Bpchar|String|String|

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Upgrade the Greenplum connector

Here are steps that help you upgrade your Greenplum connector:

1. In **Edit linked service** page, select version 2.0 and configure the linked service by referring to [linked service version 2.0 properties](#version-20).

2. The data type mapping for the Greenplum linked service version 2.0 is different from that for the version 1.0. To learn the latest data type mapping, see [Data type mapping for Greenplum](#data-type-mapping-for-greenplum).

## Differences between Greenplum version 2.0 and version 1.0

The Greenplum connector version 2.0 offers new functionalities and is compatible with most features of version 1.0. The table below shows the feature differences between version 2.0 and version 1.0.

| Version 2.0| Version 1.0 |
| --- | --- |
| The following mappings are used from Greenplum data types to interim service data type. <br><br> Decimal (Precision > 28) -> Decimal <br> Money -> Decimal <br> Timestamp with time zone -> DateTimeOffset <br>Time with time zone -> DateTimeOffset <br>Interval -> TimeSpan | The following mappings are used from Greenplum data types to interim service data type. <br><br> Decimal (Precision > 28) -> String <br> Money -> String <br> Timestamp with time zone ->String <br>Time with time zone -> String <br>Interval -> String |

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
