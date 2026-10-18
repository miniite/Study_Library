---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_mongodb_legacy/06_Data_type_mapping_for_MongoDB"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from MongoDB using Azure Data Factory or Synapse Analytics (legacy) - Data type mapping for MongoDB

[← Copy activity properties](<05_Copy_activity_properties.md>) · [Support for complex types using virtual tables →](<07_Support_for_complex_types_using_vi.md>) · section 6/7 of [Copy data from MongoDB using Azure Data Factory or Synapse Analytics (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to copy data from Mongo DB to supported sink data stores using a copy activity in a legacy Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb-legacy](https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When copying data from MongoDB, the following mappings are used from MongoDB data types to interim data types used within the service internally. See [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>) to learn about how copy activity maps the source schema and data type to the sink.

| MongoDB data type | Interim service data type |
|:--- |:--- |
| Date | Int64 |
| ObjectId | String |
| Decimal128 | String |
| TimeStamp | The most significant 32 bits -> Int64<br>The least significant 32 bits -> Int64 |
| String | String |
| Double | Double |
| Int32 | Int64 |
| Int64 | Int64 |
| Boolean | Boolean |
| Null | Null |
| JavaScript | String |
| Regular Expression | String |
| Min key | Int64 |
| Max key | Int64 |
| Binary | String |

> **Note**
> To learn about support for arrays using virtual tables, refer to [Support for complex types using virtual tables](#support-for-complex-types-using-virtual-tables) section.
>
> Currently, the following MongoDB data types aren't supported: DBPointer, Symbol, Undefined.
