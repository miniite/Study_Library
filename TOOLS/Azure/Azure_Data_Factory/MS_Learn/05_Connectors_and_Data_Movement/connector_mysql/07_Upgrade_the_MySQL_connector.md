---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_mysql/07_Upgrade_the_MySQL_connector"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from MySQL using Azure Data Factory or Synapse Analytics - Upgrade the MySQL connector

[← Data type mapping for MySQL](<06_Data_type_mapping_for_MySQL.md>) · [overview ↑](<_index.md>) · section 7/7 of [Copy data from MySQL using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about MySQL connector in Azure Data Factory and Synapse Analytics that lets you copy data from a MySQL database to a data store supported as a sink.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql](https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here are steps that help you upgrade your MySQL connector: 

1. In **Edit linked service** page, select **2.0** under **Version** and configure the linked service by referring to [Linked service properties](<03_Linked_service_properties.md#linked-service-properties>).  

1. The data type mapping for version 2.0 is different from that for version 1.0. To learn the version 2.0 data type mapping, see [Data type mapping for MySQL](<06_Data_type_mapping_for_MySQL.md#data-type-mapping-for-mysql>).

1. Version 2.0 supports more MySQL versions. For more information, see [Supported capabilities](<01_Supported_capabilities_Prerequisit.md#supported-capabilities>).

### <a name="best-practices-for-mysql-connector-recommended-version"></a> Best practices for MySQL connector version 2.0

This section introduces best practices for MySQL connector version 2.0.

#### Cannot load SSL key

- **Symptoms**: If you are using MySQL connector version 2.0 with SSL Key as a connection property, you may meet the following error message: `Could not load the client key from your_pem_file: Unrecognized PEM header: -----BEGIN PRIVATE KEY-----`

- **Cause**: Version 2.0 cannot decrypt the PCKS#8 format.

- **Recommendation**: Convert the PEM format to PCKS#1.

## Differences between MySQL version 2.0 and version 1.0

The table below shows the data type mapping differences between MySQL using version 2.0 and version 1.0.

|MySQL data type |Interim service data type (using version 2.0) |Interim service data type (using version 1.0)|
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
