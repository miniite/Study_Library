---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_schema_and_type_mapping/01_Schema_mapping"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-schema-and-type-mapping"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema and data type mapping in copy activity - Schema mapping

[← overview](<_index.md>) · [Data type mapping →](<02_Data_type_mapping.md>) · section 1/3 of [Schema and data type mapping in copy activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about how copy activity in Azure Data Factory and Azure Synapse Analytics pipelines map schemas and data types from source data to sink data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-schema-and-type-mapping](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-schema-and-type-mapping); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Default mapping

By default, copy activity maps source data to sink **by column names** in a case-sensitive manner. If the sink doesn't exist, such as when writing to files, the source field names become the sink names. If the sink already exists, it must contain all columns being copied from the source. This default mapping supports flexible schemas and schema drift from source to sink from execution to execution - all the data returned by source data store can be copied to sink.

If your source is a text file without a header line, you need to use [explicit mapping](#explicit-mapping) because the source doesn't contain column names.

### Explicit mapping

Specify explicit mapping to customize the column and field mapping from source to sink. By using explicit mapping, you can copy only part of the source data to the sink, map source data to sink with different names, or reshape tabular or hierarchical data. The copy activity:

1. Reads the data from the source and determines the source schema.
1. Applies your defined mapping.
1. Writes the data to the sink.

Learn more about:

- [Tabular source to tabular sink](#tabular-source-to-tabular-sink)
- [Hierarchical source to tabular sink](#hierarchical-source-to-tabular-sink)
- [Tabular/Hierarchical source to hierarchical sink](#tabularhierarchical-source-to-hierarchical-sink)

Configure the mapping in the Authoring UI by going to the copy activity and selecting the **mapping** tab. Or, programmatically specify the mapping in the copy activity by using the `translator` property. The following properties are supported in `translator` -> `mappings` array -> objects -> `source` and `sink`, which point to the specific column or field to map data.

| Property | Description                                                  | Required |
| -------- | ------------------------------------------------------------ | -------- |
| name | Name of the source or sink column or field. Applies to tabular source and sink. | Yes |
| ordinal | Column index. Starts from 1.
Applies and required when using delimited text without header line. | No |
| path | JSON path expression for each field to extract or map. Applies to hierarchical source and sink, for example, Azure Cosmos DB, Azure DocumentDB (with MongoDB compatibility), MongoDB, or REST connectors.
For fields under the root object, the JSON path starts with root `$`; for fields inside the array chosen by `collectionReference` property, JSON path starts from the array element without `$`. | No |
| type | Interim data type of the source or sink column. In general, you don't need to specify or change this property. To learn more, see [data type mapping](#data-type-mapping). | No |
| culture | Culture of the source or sink column. Applies when type is `Datetime` or `Datetimeoffset`. The default is `en-us`.
In general, you don't need to specify or change this property. To learn more, see [data type mapping](#data-type-mapping). | No |
| format | Format string to use when type is `Datetime` or `Datetimeoffset`. Refer to [Custom Date and Time Format Strings](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) on how to format datetime. In general, you don't need to specify or change this property. To learn more, see [data type mapping](#data-type-mapping). | No |

The following properties are supported under `translator` in addition to `mappings`:

| Property            | Description                                                  | Required |
| ------------------- | ------------------------------------------------------------ | -------- |
| collectionReference | Applies when copying data from a hierarchical source, such as Azure Cosmos DB, Azure DocumentDB (with MongoDB compatibility), MongoDB, or REST connectors.
If you want to iterate and extract data from the objects **inside an array field** with the same pattern and convert to per row per object, specify the JSON path of that array to do cross-apply. | No |

#### Tabular source to tabular sink

For example, to copy data from Salesforce to Azure SQL Database and explicitly map three columns:

1. On the copy activity, select the **mapping** tab, and then select **Import schemas** to import both source and sink schemas.

1. Map the needed fields and exclude or delete the rest.

![Map tabular to tabular](<../../_media/map_tabular_to_tabular_d26576.png>)

Configure the same mapping in the copy activity payload (see `translator`).

```json
{
    "name": "CopyActivityTabularToTabular",
    "type": "Copy",
    "typeProperties": {
        "source": { "type": "SalesforceSource" },
        "sink": { "type": "SqlSink" },
        "translator": {
            "type": "TabularTranslator",
            "mappings": [
                {
                    "source": { "name": "Id" },
                    "sink": { "name": "CustomerID" }
                },
                {
                    "source": { "name": "Name" },
                    "sink": { "name": "LastName" }
                },
                {
                    "source": { "name": "LastModifiedDate" },
                    "sink": { "name": "ModifiedDate" }
                }
            ]
        }
    },
    ...
}
```

To copy data from delimited text files without a header line, represent the columns by ordinal instead of names. 

```json
{
    "name": "CopyActivityTabularToTabular",
    "type": "Copy",
    "typeProperties": {
        "source": { "type": "DelimitedTextSource" },
        "sink": { "type": "SqlSink" },
        "translator": {
            "type": "TabularTranslator",
            "mappings": [
                {
                    "source": { "ordinal": "1" },
                    "sink": { "name": "CustomerID" }
                }, 
                {
                    "source": { "ordinal": "2" },
                    "sink": { "name": "LastName" }
                }, 
                {
                    "source": { "ordinal": "3" },
                    "sink": { "name": "ModifiedDate" }
                }
            ]
        }
    },
    ...
}
```

#### Hierarchical source to tabular sink

When you copy data from a hierarchical source to a tabular sink, the copy activity supports the following capabilities:

- Extract data from objects and arrays.
- Cross apply multiple objects with the same pattern from an array, in which case to convert one JSON object into multiple records in tabular result.

For more advanced hierarchical-to-tabular transformation, use [Data Flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>).

For example, if you have source Azure DocumentDB or MongoDB document with the following content:

```json
{
    "id": {
        "$oid": "592e07800000000000000000"
    },
    "number": "01",
    "date": "20170122",
    "orders": [
        {
            "prod": "p1",
            "price": 23
        },
        {
            "prod": "p2",
            "price": 13
        },
        {
            "prod": "p3",
            "price": 231
        }
    ],
    "city": [ { "name": "Seattle" } ]
}
```

To copy the data into a text file, use the following format with a header line. Flatten the data inside the arrays *(order_pd and order_price)* and use a cross join with the common root information *(number, date, and city)*:

| orderNumber | orderDate | order_pd | order_price | city    |
| ----------- | --------- | -------- | ----------- | ------- |
| 01          | 20170122  | P1       | 23          | Seattle |
| 01          | 20170122  | P2       | 13          | Seattle |
| 01          | 20170122  | P3       | 231         | Seattle |

Define this mapping in the Data Factory authoring UI:

1. On copy activity, go to the **Mapping** tab and select **Import schemas** to import both source and sink schemas. As the service samples the top few objects when importing schema, if any field doesn't appear, add it to the correct layer in the hierarchy - hover on an existing field name and choose to add a node, an object, or an array.

1. Select the array from which you want to iterate and extract data. The UI autopopulates **Collection reference**. Note that this operation supports only a single array.

1. Map the needed fields to sink. The service automatically determines the corresponding JSON paths for the hierarchical side.

> **Note**
> For records where the array marked as collection reference is empty and you select the check box, the entire record is skipped.

![Map hierarchical to tabular using UI](<../../_media/map_hierarchical_to_tabular_ui_21a794.png>)

You can also switch to **Advanced editor**. You can directly see and edit the fields' JSON paths. If you choose to add new mapping in this view, specify the JSON path.

![Map hierarchical to tabular using advanced editor](<../../_media/map_hierarchical_to_tabular_advanced_edi_f2aad1.png>)

You can configure the same mapping in copy activity payload (see `translator`):

```json
{
    "name": "CopyActivityHierarchicalToTabular",
    "type": "Copy",
    "typeProperties": {
        "source": { "type": "MongoDbV2Source" },
        "sink": { "type": "DelimitedTextSink" },
        "translator": {
            "type": "TabularTranslator",
            "mappings": [
                {
                    "source": { "path": "$['number']" },
                    "sink": { "name": "orderNumber" }
                },
                {
                    "source": { "path": "$['date']" },
                    "sink": { "name": "orderDate" }
                },
                {
                    "source": { "path": "['prod']" },
                    "sink": { "name": "order_pd" }
                },
                {
                    "source": { "path": "['price']" },
                    "sink": { "name": "order_price" }
                },
                {
                    "source": { "path": "$['city'][0]['name']" },
                    "sink": { "name": "city" }
                }
            ],
            "collectionReference": "$['orders']"
        }
    },
    ...
}
```

#### Tabular/Hierarchical source to hierarchical sink

The user experience flow is similar to [Hierarchical source to tabular sink](#hierarchical-source-to-tabular-sink). 

When copying data from a tabular source to a hierarchical sink, the service doesn't support writing to an array inside an object.

When copying data from a hierarchical source to a hierarchical sink, you can preserve an entire layer's hierarchy by selecting the object or array and mapping to sink without touching the inner fields.

For more advanced data reshape transformation, use [Data Flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>).

### Parameterize mapping

To create a templatized pipeline that dynamically copies a large number of objects, first determine whether you can use the [default mapping](#default-mapping) or if you need to define [explicit mapping](#explicit-mapping) for each object.

If you need explicit mapping, follow these steps:

1. Define a parameter with an object type at the pipeline level, such as `mapping`.

1. Parameterize the mapping: On the copy activity, go to the mapping tab, choose to add dynamic content, and select the parameter you created. The activity payload is the following:

    ```json
    {
        "name": "CopyActivityHierarchicalToTabular",
        "type": "Copy",
        "typeProperties": {
            "source": {...},
            "sink": {...},
            "translator": {
                "value": "@pipeline().parameters.mapping",
                "type": "Expression"
            },
            ...
        }
    }
    ```

1. Construct the value to pass into the mapping parameter. It should be the entire object of the `translator` definition. For samples, see the [explicit mapping](#explicit-mapping) section. For example, for tabular source to tabular sink copy, the value should be `{"type":"TabularTranslator","mappings":[{"source":{"name":"Id"},"sink":{"name":"CustomerID"}},{"source":{"name":"Name"},"sink":{"name":"LastName"}},{"source":{"name":"LastModifiedDate"},"sink":{"name":"ModifiedDate"}}]}`.
