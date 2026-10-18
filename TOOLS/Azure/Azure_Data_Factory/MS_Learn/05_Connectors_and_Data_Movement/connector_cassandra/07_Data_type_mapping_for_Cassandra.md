---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_cassandra/07_Data_type_mapping_for_Cassandra"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-cassandra"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Cassandra using Azure Data Factory or Synapse Analytics - Data type mapping for Cassandra

[← Copy activity properties](<06_Copy_activity_properties.md>) · [Work with collections when using version 2.0 →](<08_Work_with_collections_when_using_v.md>) · section 7/10 of [Copy data from Cassandra using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how to copy data from Cassandra to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-cassandra](https://learn.microsoft.com/en-us/azure/data-factory/connector-cassandra); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When copying data from Cassandra, the following mappings are used from Cassandra data types to interim data types used internally within the service. See [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>) to learn about how copy activity maps the source schema and data type to the sink.

| Cassandra data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:--- |:--- |:--- |
| ASCII |String |String |
| BIGINT |Int64 |Int64 |
| BLOB |Byte[] |Byte[] |
| BOOLEAN |Boolean |Boolean |
| DATE | DateTime | DateTime |
| DECIMAL |Decimal |Decimal |
| DOUBLE |Double |Double |
| FLOAT |Single |Single |
| INET |String |String |
| INT |Int32 |Int32 |
| SMALLINT | Short | Int16 |
| TEXT |String |String |
| TIMESTAMP |DateTime |DateTime |
| TIMEUUID |Guid |Guid |
| TINYINT | SByte | Int16 |
| UUID |Guid |Guid |
| VARCHAR |String |String |
| VARINT |Decimal |Decimal |

> **Note**
> For collection types (map, set, list, etc.) under version 1.0, refer to [Work with Cassandra collection types using virtual table when using version 1.0](#work-with-collections-using-virtual-table-when-using-version-10) section.
>
> User-defined types are not supported.
>
> The length of Binary Column and String Column lengths cannot be greater than 4000.
>
