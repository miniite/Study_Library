---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_connector_format/02_Azure_Cosmos_DB_and_JSON_format"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot connector and format issues in mapping data flows in Azure Data Factory - Azure Cosmos DB and JSON format

[← Azure Blob Storage](<01_Azure_Blob_Storage.md>) · [Azure Data Lake Storage Gen1 →](<03_Azure_Data_Lake_Storage_Gen1.md>) · section 2/11 of [Troubleshoot connector and format issues in mapping data flows in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Learn how to troubleshoot data flow problems related to connector and format in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Support customized schemas in the source

#### Symptoms
When you want to use the ADF data flow to move or transfer data from Azure Cosmos DB/JSON into other data stores, some columns of the source data might be missed.

#### Cause
For the schema-free connectors (the column number, column name and column data type of each row can be different when comparing with others), by default, ADF uses sample rows (for example, top 100 or 1,000 rows data) to infer the schema, and the inferred result are used as a schema to read data. So if your data stores have extra columns that don't appear in sample rows, the data of these extra columns aren't read, moved, or transferred into sink data stores.

#### Recommendation
To overwrite the default behavior and bring in other fields, ADF provides options for you to customize the source schema. You can specify additional/missing columns that could be missing in schema-infer-result in the data flow source projection to read the data, and you can apply one of the following options to set the customized schema. Usually, **Option-1** is more preferred.

- **Option-1**: Compared with the original source data that might be one large file, table, or container that contains millions of rows with complex schemas, you can create a temporary table/container with a few rows that contain all the columns you want to read, and then move on to the following operation:

    1. Use the data flow source **Debug Settings** to have **Import projection** with sample files/tables to get the complete schema. You can follow the steps in the following picture:<br/>

        ![Screenshot that shows the first part of the first option to customize the source schema.](<../../_media/customize_schema_option_1_1_8e61fb.png>)<br/>
         1. Select **Debug settings** in the data flow canvas.
         1. In the pop-up pane, select **Sample table** under the **cosmosSource** tab, and enter the name of your table in the **Table** block.
         1. Select **Save** to save your settings.
         1. Select **Import projection**.<br/>  
    
    1. Change the **Debug Settings** back to use the source dataset for the remaining data movement/transformation. You can move on with the steps in the following picture:<br/>

        ![Screenshot that shows the second part of the first option to customize the source schema.](<../../_media/customize_schema_option_1_2_714a26.png>) <br/>   
         1. Select **Debug settings** in the data flow canvas.
         1. In the pop-up pane, select **Source dataset** under the **cosmosSource** tab.
         1. Select **Save** to save your settings.<br/>
    
    Afterwards, the ADF data flow runtime will honor and use the customized schema to read data from the original data store. <br/>

- **Option-2**: If you're familiar with the schema and DSL language of the source data, you can manually update the data flow source script to add additional/missed columns to read the data. An example is shown in the following picture: 

    ![Screenshot that shows the second option to customize the source schema.](<../../_media/customize_schema_option_2_3dca0b.png>)

### Support map type in the source

#### Symptoms
In ADF data flows, map data type can't be directly supported in Azure Cosmos DB or JSON source, so you can't get the map data type under "Import projection".

#### Cause
For Azure Cosmos DB and JSON, they're schema-free connectivity and related spark connector uses sample data to infer the schema, and then that schema is used as the Azure Cosmos DB/JSON source schema. When inferring the schema, the Azure Cosmos DB/JSON Spark connector can only infer object data as a struct rather than a map data type, and that's why map type can't be directly supported.

#### Recommendation 
To solve this issue, refer to the following examples and steps to manually update the script (DSL) of the Azure Cosmos DB/JSON source to get the map data type support.

**Examples**:

![Screenshot that shows examples of updating the script (DSL) of the Azure Cosmos DB/JSON source.](<../../_media/script_example_94628b.png>) 
    
**Step-1**: Open the script of the data flow activity.

![Screenshot that shows how to open the script of the data flow activity.](<../../_media/open_script_dfeaeb.png>) 
    
**Step-2**: Update the DSL to get the map type support by referring to the examples above.

![Screenshot that shows how to update the DSL.](<../../_media/update_dsl_6ec838.png>) 

The map type support:

|Type |Is the map type supported?   |Comments|
|-------------------------|-----------|------------|
|Excel, CSV  |No      |Both are tabular data sources with the primitive type, so there's no need to support the map type. |
|Orc, Avro |Yes |None.|
|JSON|Yes |The map type can't be directly supported. Follow the recommendation part in this section to update the script (DSL) under the source projection.|
|Azure Cosmos DB |Yes |The map type can't be directly supported. Follow the recommendation part in this section to update the script (DSL) under the source projection.|
|Parquet |Yes |Today the complex data type isn't supported on the parquet dataset, so you need to use the "Import projection" under the data flow parquet source to get the map type.|
|XML |No |None.|

### Consume JSON files generated by copy activities

#### Symptoms

If you use the copy activity to generate some JSON files, and then try to read these files in data flows, you fail with the error message: `JSON parsing error, unsupported encoding or multiline`

#### Cause

There are following limitations on JSON for copy and data flows respectively:

- For Unicode encodings (utf-8, utf-16, utf-32) JSON files, copy activities always generate the JSON files with BOM.
- The data flow JSON source with "Single document" enabled doesn't support Unicode encoding with BOM.

    ![Screenshot that shows the enabled 'Single document'.](<../../_media/enabled_single_document_816ef8.png>) 

So you might experience issues if the following criteria are met:

- The sink dataset used by the copy activity is set to Unicode encoding (utf-8, utf-16, utf-16be, utf-32, utf-32be) or the default is used.
- The copy sink is set to use "Array of objects" file pattern as shown in the following picture, no matter whether "Single document" is enabled or not in the data flow JSON source. 

    ![Screenshot that shows the set 'Array of objects' pattern.](<../../_media/array_of_objects_pattern_5250d9.png>) 
   
#### Recommendation

- Always use the default file pattern or explicit "Set of objects" pattern in the copy sink if the generated files are used in data flows.
- Disable the "Single document" option in the data flow JSON source.

>[!Note]
> Using "Set of objects" is also the recommended practice from the performance perspective. As the "Single document" JSON in the data flow can't enable parallel reading for single large files, this recommendation does not have any negative impact.

### The query with parameters doesn't work

#### Symptoms

Mapping data flows in Azure Data Factory supports the use of parameters. The parameter values are set by the calling pipeline via the Execute Data Flow activity, and using parameters is a good way to make your data flow general-purpose, flexible, and reusable. You can parameterize data flow settings and expressions with these parameters: [Parameterizing mapping data flows](<../../06_Control_Flow_Parameters_and_Triggers/parameters_data_flow.md>).

After setting parameters and using them in the query of data flow source, they do not take effective.

#### Cause

You encounter this error due to your wrong configuration.

#### Recommendation

Use the following rules to set parameters in the query, and for more detailed information, refer to [Build expressions in mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_expression_builder/_index.md>).

1. Apply double quotes at the beginning of the SQL statement.
2. Use single quotes around the parameter.
3. Use lowercase letters for all CLAUSE statements.

For example:

![Screenshot that shows the set parameter in the query.](<../../_media/set_parameter_in_query_4928d6.png>)
