---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_hive/07_Mapping_data_flow_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-hive"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data from Hive using Azure Data Factory - Mapping data flow properties

[← Copy activity properties](<06_Copy_activity_properties.md>) · [Data type mapping for Hive →](<08_Data_type_mapping_for_Hive.md>) · section 7/9 of [Copy and transform data from Hive using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Learn how to copy data from Hive to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-hive](https://learn.microsoft.com/en-us/azure/data-factory/connector-hive); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The hive connector is supported as an [inline dataset](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_source/01_Inline_datasets.md#inline-datasets>) source in mapping data flows. Read using a query or directly from a Hive table in HDInsight. Hive data gets staged in a storage account as parquet files before getting transformed as part of a data flow. 

### Source properties

The below table lists the properties supported by a hive source. You can edit these properties in the **Source options** tab.

| Name | Description | Required | Allowed values | Data flow script property |
| ---- | ----------- | -------- | -------------- | ---------------- |
| Store | Store must be `hive` | yes |  `hive` | store | 
| Format | Whether you are reading from a table or query | yes | `table` or `query` | format |
| Schema name | If reading from a table, the schema of the source table |  yes, if format is `table` | String | schemaName |
| Table name | If reading from a table, the table name |   yes, if format is `table` | String | tableName |
| Query | If format is `query`, the source query on the Hive linked service | yes, if format is `query` | String | query |
| Staged | Hive table will always be staged. | yes | `true` | staged |
| Storage Container | Storage container used to stage data before reading from Hive or writing to Hive. The hive cluster must have access to this container. | yes | String | storageContainer |
| Staging database | The schema/database where the user account specified in the linked service has access to. It is used to create external tables during staging and dropped afterwards | no | `true` or `false` | stagingDatabaseName |
| Pre SQL Scripts | SQL code to run on the Hive table before reading the data | no | String | preSQLs |

#### Source example

Below is an example of a Hive source configuration:

![Hive source example](<../../_media/hive_source_6c0eaa.png>)

These settings translate into the following data flow script:

```
source(
    allowSchemaDrift: true,
    validateSchema: false,
    ignoreNoFilesFound: false,
    format: 'table',
    store: 'hive',
    schemaName: 'default',
    tableName: 'hivesampletable',
    staged: true,
    storageContainer: 'khive',
    storageFolderPath: '',
    stagingDatabaseName: 'default') ~> hivesource
```
### Known limitations

* Complex types such as arrays, maps, structs, and unions are not supported for read. 
* Hive connector only supports Hive tables in Azure HDInsight of version 4.0 or greater (Apache Hive 3.1.0)
* By default, Hive driver provides "tableName.columnName" in sink. If you do not wish to see the table name in the column name, then there are two ways to fix this.
  a. Check the setting "hive.resultset.use.unique.column.names" in Hive server side and set it to false.
  b. Use column mapping to rename the column name.
