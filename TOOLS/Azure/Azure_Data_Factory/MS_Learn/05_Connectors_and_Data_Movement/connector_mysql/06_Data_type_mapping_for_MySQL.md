---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_mysql/06_Data_type_mapping_for_MySQL"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from MySQL using Azure Data Factory or Synapse Analytics - Data type mapping for MySQL

[← Copy activity properties](<05_Copy_activity_properties.md>) · [Upgrade the MySQL connector →](<07_Upgrade_the_MySQL_connector.md>) · section 6/7 of [Copy data from MySQL using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn about MySQL connector in Azure Data Factory and Synapse Analytics that lets you copy data from a MySQL database to a data store supported as a sink.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql](https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When copying data from MySQL, the following mappings are used from MySQL data types to interim data types used by the service internally. See [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>) to learn about how copy activity maps the source schema and data type to the sink.

| MySQL data type | Interim service data type (for version 2.0)| Interim service data type (for version 1.0) |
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
