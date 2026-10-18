---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_mariadb/06_Data_type_mapping_for_MariaDB"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-mariadb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from MariaDB using Azure Data Factory or Synapse Analytics - Data type mapping for MariaDB

[← Copy activity properties](<05_Copy_activity_properties.md>) · [overview ↑](<_index.md>) · section 6/6 of [Copy data from MariaDB using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to copy data from MariaDB to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-mariadb](https://learn.microsoft.com/en-us/azure/data-factory/connector-mariadb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When copying data from MariaDB, the following mappings are used from MariaDB data types to interim data types used by the service internally. See [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>) to learn about how copy activity maps the source schema and data type to the sink.

| MariaDB data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:--- |:--- |:--- |
| BIGINT | Int64 | Int64 |
| BIGINT UNSIGNED | UInt64 | Decimal |
| BIT(1) | UInt64 | Boolean |
| BIT(M), M>1 | UInt64 | Byte[] |
| BLOB |Byte[] |Byte[] |
| BOOL |Boolean <br/>(If TreatTinyAsBoolean=false, it is mapped as SByte. TreatTinyAsBoolean is true by default) | Int16 |
| CHAR | String  | String |
| DATE | Datetime  | Datetime  |
| DATETIME | Datetime  | Datetime  |
| DECIMAL | Decimal | Decimal, String |
| DOUBLE | Double  | Double  |
| DOUBLE PRECISION | Double  | Double  |
| ENUM | String  | String  |
| FLOAT | Single  | Single  |
| INT | Int32  | Int32  |
| INT UNSIGNED | Int64 | Int64 |
| INTEGER | Int32  | Int32  |
| INTEGER UNSIGNED | UInt32 | Int64  |
| JSON |String |Byte[]|
| LONG VARBINARY | Byte[] | Byte[]  |
| LONG VARCHAR | String | String  |
| LONGBLOB |Byte[] |Byte[] |
| LONGTEXT |String | String  |
| MEDIUMBLOB |Byte[] | Byte[]  |
| MEDIUMINT |Int32 | Int32  |
| MEDIUMINT UNSIGNED |UInt32 |Int64 |
| MEDIUMTEXT |String |String |
| NUMERIC |Decimal |Decimal |
| REAL |Double |Double |
| SET |String |String |
| SMALLINT |Int16 |Int16 |
| SMALLINT UNSIGNED | UInt16 |Int32 |
| TEXT |String |String |
| TIME |TimeSpan |TimeSpan |
| TIMESTAMP |Datetime |Datetime |
| TINYBLOB |Byte[] |Byte[] |
| TINYINT |SByte | Int16  |
| TINYINT unsigned |Int16 | Int16 |
| TINYTEXT | String | String |
| VARCHAR | String | String |
| YEAR | Int | Int |

## Lookup activity properties

To learn details about the properties, check [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Upgrade the MariaDB connector

Here are steps that help you upgrade your MariaDB connector: 

1. In **Edit linked service** page, select **2.0** under **Version** and configure the linked service by referring to [Linked service properties](<04_Linked_service_properties.md#linked-service-properties>).

1. The data type mapping for version 2.0 is different from that for version 1.0. To learn the version 2.0 data type mapping, see [Data type mapping for MariaDB](<06_Data_type_mapping_for_MariaDB.md#data-type-mapping-for-mariadb>).

1. The latest driver version v2 supports more MariaDB versions. For more information, see [Supported capabilities](<01_Supported_capabilities.md#supported-capabilities>).

## Differences between MariaDB version 2.0 and version 1.0

The table below shows the data type mapping differences between MariaDB version 2.0 and version 1.0.

|MariaDB data type |Interim service data type (using version 2.0) |Interim service data type (using version 1.0)|
|:---|:---|:---|
|BIGINT UNSIGNED|UInt64|Decimal|
|BIT(1)| UInt64|Boolean|
|BIT(M), M>1|UInt64|Byte[]|
|BOOL|Boolean|Int16|
|DECIMAL | Decimal | Decimal, String |
|INTEGER UNSIGNED |UInt32|Int64|
|JSON|String|Byte[]|
|MEDIUMINT UNSIGNED |UInt32|Int64|
|SMALLINT UNSIGNED |UInt16|Int32|
|TINYINT |SByte| Int16|

## Related content

For a list of data stores supported as sources and sinks by the copy activity, see [supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
