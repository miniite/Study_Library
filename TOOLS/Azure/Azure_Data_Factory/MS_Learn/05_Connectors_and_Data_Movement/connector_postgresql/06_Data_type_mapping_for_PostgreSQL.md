---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_postgresql/06_Data_type_mapping_for_PostgreSQL"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-postgresql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from PostgreSQL V2 using Azure Data Factory or Synapse Analytics - Data type mapping for PostgreSQL

[← Copy activity properties](<05_Copy_activity_properties.md>) · [overview ↑](<_index.md>) · section 6/6 of [Copy data from PostgreSQL V2 using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to copy data from PostgreSQL V2 to supported sink data stores by using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-postgresql](https://learn.microsoft.com/en-us/azure/data-factory/connector-postgresql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When copying data from PostgreSQL, the following mappings are used from PostgreSQL data types to interim data types used by the service internally. See [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>) to learn about how copy activity maps the source schema and data type to the sink.

|PostgreSQL data type | Interim service data type for PostgreSQL V2 | Interim service data type for PostgreSQL V1 |
|:---|:---|:---|
|`SmallInt`|`Int16`|`Int16`|
|`Integer`|`Int32`|`Int32`|
|`BigInt`|`Int64`|`Int64`|
|`Decimal` (Precision <= 28)|`Decimal`|`Decimal`|
|`Decimal` (Precision > 28)|Unsupported |`String`|
|`Numeric`|`Decimal`|`Decimal`|
|`Real`|`Single`|`Single`|
|`Double`|`Double`|`Double`|
|`SmallSerial`|`Int16`|`Int16`|
|`Serial`|`Int32`|`Int32`|
|`BigSerial`|`Int64`|`Int64`|
|`Money`|`Decimal`|`String`|
|`Char`|`String`|`String`|
|`Varchar`|`String`|`String`|
|`Text`|`String`|`String`|
|`Bytea`|`Byte[]`|`Byte[]`|
|`Timestamp`|`DateTime`|`DateTime`|
|`Timestamp with time zone`|`DateTime`|`String`|
|`Date`|`DateTime`|`DateTime`|
|`Time`|`TimeSpan`|`TimeSpan`|
|`Time with time zone`|`DateTimeOffset`|`String`|
|`Interval`|`TimeSpan`|`String`|
|`Boolean`|`Boolean`|`Boolean`|
|`Point`|`String`|`String`|
|`Line`|`String`|`String`|
|`Iseg`|`String`|`String`|
|`Box`|`String`|`String`|
|`Path`|`String`|`String`|
|`Polygon`|`String`|`String`|
|`Circle`|`String`|`String`|
|`Cidr`|`String`|`String`|
|`Inet`|`String`|`String`|
|`Macaddr`|`String`|`String`|
|`Macaddr8`|`String`|`String`|
|`Tsvector`|`String`|`String`|
|`Tsquery`|`String`|`String`|
|`UUID`|`Guid`|`Guid`|
|`Json`|`String`|`String`|
|`Jsonb`|`String`|`String`|
|`Array`|`String`|`String`|
|`Bit`|`Byte[]`|`Byte[]`|
|`Bit varying`|`Byte[]`|`Byte[]`|
|`XML`|`String`|`String`|
|`IntArray`|`String`|`String`|
|`TextArray`|`String`|`String`|
|`NumericArray`|`String`|`String`|
|`DateArray`|`String`|`String`|
|`Range`|`String`|`String`|
|`Bpchar`|`String`|`String`|

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Upgrade the PostgreSQL connector

Here are steps that help you upgrade your PostgreSQL connector:

1. Create a new PostgreSQL linked service and configure it by referring to [Linked service properties](#linked-service-properties).

1. The data type mapping for the PostgreSQL V2 connector is different from that for V1. To learn the latest data type mapping, see [Data type mapping for PostgreSQL](#data-type-mapping-for-postgresql).

## Differences between PostgreSQL V2 and V1

The table below shows the data type mapping differences between PostgreSQL V2 and V1.

|PostgreSQL data type|Interim service data type for PostgreSQL V2|Interim service data type for PostgreSQL V1|
|:---|:---|:---|
|Money|Decimal|String|
|Timestamp with time zone |DateTime|String|
|Time with time zone |DateTimeOffset|String|
|Interval | TimeSpan|String|
|BigDecimal|Not supported. As an alternative, utilize `to_char()` function to convert BigDecimal to String.|String|

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
