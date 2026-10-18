---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_pow/07_Create_datasets"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell - Create datasets

[← Create linked services](<06_Create_linked_services.md>) · [Create a pipeline →](<08_Create_a_pipeline.md>) · section 7/13 of [Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/13)** - In this tutorial, you create an Azure Data Factory with a pipeline that loads delta data from multiple tables in a SQL Server database to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create datasets to represent the data source, the data destination, and the place to store the watermark.

### Create a source dataset

1. Create a JSON file named **SourceDataset.json** in the same folder with the following content:

   ```json
   {
        "name":"SourceDataset",
        "properties":{
            "linkedServiceName":{
                "referenceName":"SqlServerLinkedService",
                "type":"LinkedServiceReference"
            },
            "annotations":[

            ],
            "type":"SqlServerTable",
            "schema":[

            ]
        }
   }
   ```

   The Copy activity in the pipeline uses a SQL query to load the data rather than load the entire table.

2. Run the **Set-AzDataFactoryV2Dataset** cmdlet to create the dataset SourceDataset.

   ```powershell
   Set-AzDataFactoryV2Dataset -DataFactoryName $dataFactoryName -ResourceGroupName $resourceGroupName -Name "SourceDataset" -File ".\SourceDataset.json"
   ```

   Here is the sample output of the cmdlet:

   ```output
   DatasetName       : SourceDataset
   ResourceGroupName : <ResourceGroupName>
   DataFactoryName   : <DataFactoryName>
   Structure         :
   Properties        : Microsoft.Azure.Management.DataFactory.Models.SqlServerTableDataset
   ```

### Create a sink dataset

1. Create a JSON file named **SinkDataset.json** in the same folder with the following content. The tableName element is set by the pipeline dynamically at runtime. The ForEach activity in the pipeline iterates through a list of table names and passes the table name to this dataset in each iteration.

   ```json
    {
        "name":"SinkDataset",
        "properties":{
            "linkedServiceName":{
                "referenceName":"AzureSQLDatabaseLinkedService",
                "type":"LinkedServiceReference"
            },
            "parameters":{
                "SinkTableName":{
                    "type":"String"
                }
            },
            "annotations":[

            ],
            "type":"AzureSqlTable",
            "typeProperties":{
                "tableName":{
                    "value":"@dataset().SinkTableName",
                    "type":"Expression"
                }
            }
        }
    }
   ```

2. Run the **Set-AzDataFactoryV2Dataset** cmdlet to create the dataset SinkDataset.

   ```powershell
   Set-AzDataFactoryV2Dataset -DataFactoryName $dataFactoryName -ResourceGroupName $resourceGroupName -Name "SinkDataset" -File ".\SinkDataset.json"
   ```

    Here is the sample output of the cmdlet:

   ```output
   DatasetName       : SinkDataset
   ResourceGroupName : <ResourceGroupName>
   DataFactoryName   : <DataFactoryName>
   Structure         :
   Properties        : Microsoft.Azure.Management.DataFactory.Models.AzureSqlTableDataset
   ```

### Create a dataset for a watermark

In this step, you create a dataset for storing a high watermark value.

1. Create a JSON file named **WatermarkDataset.json** in the same folder with the following content:

   ```json
    {
        "name": " WatermarkDataset ",
        "properties": {
            "type": "AzureSqlTable",
            "typeProperties": {
                "tableName": "watermarktable"
            },
            "linkedServiceName": {
                "referenceName": "AzureSQLDatabaseLinkedService",
                "type": "LinkedServiceReference"
            }
        }
    }
   ```

2. Run the **Set-AzDataFactoryV2Dataset** cmdlet to create the dataset WatermarkDataset.

   ```powershell
   Set-AzDataFactoryV2Dataset -DataFactoryName $dataFactoryName -ResourceGroupName $resourceGroupName -Name "WatermarkDataset" -File ".\WatermarkDataset.json"
   ```

   Here is the sample output of the cmdlet:

   ```output
   DatasetName       : WatermarkDataset
   ResourceGroupName : <ResourceGroupName>
   DataFactoryName   : <DataFactoryName>
   Structure         :
   Properties        : Microsoft.Azure.Management.DataFactory.Models.AzureSqlTableDataset
   ```
