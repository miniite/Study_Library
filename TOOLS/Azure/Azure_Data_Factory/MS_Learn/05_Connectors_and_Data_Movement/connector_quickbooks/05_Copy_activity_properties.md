---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_quickbooks/05_Copy_activity_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from QuickBooks Online by using Azure Data Factory or Azure Synapse Analytics - Copy activity properties

[← Dataset properties](<04_Dataset_properties.md>) · [Quickbooks connector lifecycle and upgrade →](<06_Quickbooks_connector_lifecycle_and.md>) · section 5/6 of [Copy data from QuickBooks Online by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to copy data from QuickBooks Online to supported sink data stores by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks](https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a full list of sections and properties available for defining activities, see [Pipelines and activities in Azure Data Factory and Azure Synapse Analytics](<../../04_Core_Concepts/concepts_pipelines_activities/_index.md>). This section provides a list of properties that the QuickBooks source supports.

### QuickBooks as source

To copy data from QuickBooks Online, set the source type in the copy activity to `QuickBooksSource`. The QuickBooks dataset supports the following properties in the copy activity's `source` section:

| Property | Description | Required |
|:--- |:--- |:--- |
| `type` | The type of the copy activity source. It must be set to `QuickBooksSource`. | Yes |
| `query` | Use the custom SQL query to read data. <br><br>For version 2.0 of the QuickBooks connector, you can use only the QuickBooks native query, with limitations. For more information, see [Query operations and syntax](https://developer.intuit.com/app/developer/qbo/docs/learn/explore-the-quickbooks-online-api/data-queries) on the Intuit Developer site. <br><br>For version 1.0 of the QuickBooks connector, you can use the SQL-92 query. For example: `"SELECT * FROM "Bill" WHERE Id = '123'"`. | No (if `tableName` in the dataset is specified) |

Here's an example:

```json
"activities":[
    {
        "name": "CopyFromQuickBooks",
        "type": "Copy",
        "inputs": [
            {
                "referenceName": "<QuickBooks input dataset name>",
                "type": "DatasetReference"
            }
        ],
        "outputs": [
            {
                "referenceName": "<output dataset name>",
                "type": "DatasetReference"
            }
        ],
        "typeProperties": {
            "source": {
                "type": "QuickBooksSource",
                "query": "SELECT * FROM \"Bill\" WHERE Id = '123' "
            },
            "sink": {
                "type": "<sink type>"
            }
        }
    }
]
```

For a full list of available sections and properties for defining activities, see [Pipelines and activities in Azure Data Factory and Azure Synapse Analytics](<../../04_Core_Concepts/concepts_pipelines_activities/_index.md>).

## Copy data from QuickBooks Desktop

The copy activity in the service can't copy data directly from QuickBooks Desktop. To copy data from QuickBooks Desktop, export your QuickBooks data to a comma-separated values (CSV) file and then upload the file to Azure Blob Storage. From there, you can use the service to copy the data to the sink of your choice.

## Data type mapping for Quickbooks

When you copy data from QuickBooks, the following mappings apply from the QuickBooks data types to the internal data types that the service uses. To learn about how the copy activity maps the source schema and data type to the sink, see [Schema and data type mapping in copy activity](<../copy_activity_schema_and_type_mapping/_index.md>).

| QuickBooks data type | Interim service data type (for version 2.0) | Interim service data type (for version 1.0) |
|:--- |:--- |:--- |
| `String`| `string`| `string` |
| `Boolean` | `bool` | `bool` |
| `DateTime` | `datetime` | `datetime` |
| `Decimal` | `decimal (15,2)`  | `decimal (15, 2)` |
| `Enum` | `string` | `string` |
| `Date` | `datetime` | `datetime` |
| `BigDecimal` | `decimal (15,2)` | `decimal (15, 2)` |
| `Integer` | `int` | `int` |

## Lookup activity properties

For details about the properties of the lookup activity, see [Lookup activity in Azure Data Factory and Azure Synapse Analytics](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).
