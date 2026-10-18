---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_pow/08_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell - Create a pipeline

[← Create datasets](<07_Create_datasets.md>) · [Run the pipeline →](<09_Run_the_pipeline.md>) · section 8/13 of [Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/13)** - In this tutorial, you create an Azure Data Factory with a pipeline that loads delta data from multiple tables in a SQL Server database to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The pipeline takes a list of table names as a parameter. The **ForEach activity** iterates through the list of table names and performs the following operations:

1. Use the **Lookup activity** to retrieve the old watermark value (the initial value or the one that was used in the last iteration).

2. Use the **Lookup activity** to retrieve the new watermark value (the maximum value of the watermark column in the source table).

3. Use the **Copy activity** to copy data between these two watermark values from the source database to the destination database.

4. Use the **StoredProcedure activity** to update the old watermark value to be used in the first step of the next iteration.

### Create the pipeline

1. Create a JSON file named **IncrementalCopyPipeline.json** in the same folder with the following content:

   ```json
    {
        "name":"IncrementalCopyPipeline",
        "properties":{
            "activities":[
                {
                    "name":"IterateSQLTables",
                    "type":"ForEach",
                    "dependsOn":[

                    ],
                    "userProperties":[

                    ],
                    "typeProperties":{
                        "items":{
                            "value":"@pipeline().parameters.tableList",
                            "type":"Expression"
                        },
                        "isSequential":false,
                        "activities":[
                            {
                                "name":"LookupOldWaterMarkActivity",
                                "type":"Lookup",
                                "dependsOn":[

                                ],
                                "policy":{
                                    "timeout":"7.00:00:00",
                                    "retry":0,
                                    "retryIntervalInSeconds":30,
                                    "secureOutput":false,
                                    "secureInput":false
                                },
                                "userProperties":[

                                ],
                                "typeProperties":{
                                    "source":{
                                        "type":"AzureSqlSource",
                                        "sqlReaderQuery":{
                                            "value":"select * from watermarktable where TableName  =  '@{item().TABLE_NAME}'",
                                            "type":"Expression"
                                        }
                                    },
                                    "dataset":{
                                        "referenceName":"WatermarkDataset",
                                        "type":"DatasetReference"
                                    }
                                }
                            },
                            {
                                "name":"LookupNewWaterMarkActivity",
                                "type":"Lookup",
                                "dependsOn":[

                                ],
                                "policy":{
                                    "timeout":"7.00:00:00",
                                    "retry":0,
                                    "retryIntervalInSeconds":30,
                                    "secureOutput":false,
                                    "secureInput":false
                                },
                                "userProperties":[

                                ],
                                "typeProperties":{
                                    "source":{
                                        "type":"SqlServerSource",
                                        "sqlReaderQuery":{
                                            "value":"select MAX(@{item().WaterMark_Column}) as NewWatermarkvalue from @{item().TABLE_NAME}",
                                            "type":"Expression"
                                        }
                                    },
                                    "dataset":{
                                        "referenceName":"SourceDataset",
                                        "type":"DatasetReference"
                                    },
                                    "firstRowOnly":true
                                }
                            },
                            {
                                "name":"IncrementalCopyActivity",
                                "type":"Copy",
                                "dependsOn":[
                                    {
                                        "activity":"LookupOldWaterMarkActivity",
                                        "dependencyConditions":[
                                            "Succeeded"
                                        ]
                                    },
                                    {
                                        "activity":"LookupNewWaterMarkActivity",
                                        "dependencyConditions":[
                                            "Succeeded"
                                        ]
                                    }
                                ],
                                "policy":{
                                    "timeout":"7.00:00:00",
                                    "retry":0,
                                    "retryIntervalInSeconds":30,
                                    "secureOutput":false,
                                    "secureInput":false
                                },
                                "userProperties":[

                                ],
                                "typeProperties":{
                                    "source":{
                                        "type":"SqlServerSource",
                                        "sqlReaderQuery":{
                                            "value":"select * from @{item().TABLE_NAME} where @{item().WaterMark_Column} > '@{activity('LookupOldWaterMarkActivity').output.firstRow.WatermarkValue}' and @{item().WaterMark_Column} <= '@{activity('LookupNewWaterMarkActivity').output.firstRow.NewWatermarkvalue}'",
                                            "type":"Expression"
                                        }
                                    },
                                    "sink":{
                                        "type":"AzureSqlSink",
                                        "sqlWriterStoredProcedureName":{
                                            "value":"@{item().StoredProcedureNameForMergeOperation}",
                                            "type":"Expression"
                                        },
                                        "sqlWriterTableType":{
                                            "value":"@{item().TableType}",
                                            "type":"Expression"
                                        },
                                        "storedProcedureTableTypeParameterName":{
                                            "value":"@{item().TABLE_NAME}",
                                            "type":"Expression"
                                        },
                                        "disableMetricsCollection":false
                                    },
                                    "enableStaging":false
                                },
                                "inputs":[
                                    {
                                        "referenceName":"SourceDataset",
                                        "type":"DatasetReference"
                                    }
                                ],
                                "outputs":[
                                    {
                                        "referenceName":"SinkDataset",
                                        "type":"DatasetReference",
                                        "parameters":{
                                            "SinkTableName":{
                                                "value":"@{item().TABLE_NAME}",
                                                "type":"Expression"
                                            }
                                        }
                                    }
                                ]
                            },
                            {
                                "name":"StoredProceduretoWriteWatermarkActivity",
                                "type":"SqlServerStoredProcedure",
                                "dependsOn":[
                                    {
                                        "activity":"IncrementalCopyActivity",
                                        "dependencyConditions":[
                                            "Succeeded"
                                        ]
                                    }
                                ],
                                "policy":{
                                    "timeout":"7.00:00:00",
                                    "retry":0,
                                    "retryIntervalInSeconds":30,
                                    "secureOutput":false,
                                    "secureInput":false
                                },
                                "userProperties":[

                                ],
                                "typeProperties":{
                                    "storedProcedureName":"[dbo].[usp_write_watermark]",
                                    "storedProcedureParameters":{
                                        "LastModifiedtime":{
                                            "value":{
                                                "value":"@{activity('LookupNewWaterMarkActivity').output.firstRow.NewWatermarkvalue}",
                                                "type":"Expression"
                                            },
                                            "type":"DateTime"
                                        },
                                        "TableName":{
                                            "value":{
                                                "value":"@{activity('LookupOldWaterMarkActivity').output.firstRow.TableName}",
                                                "type":"Expression"
                                            },
                                            "type":"String"
                                        }
                                    }
                                },
                                "linkedServiceName":{
                                    "referenceName":"AzureSQLDatabaseLinkedService",
                                    "type":"LinkedServiceReference"
                                }
                            }
                        ]
                    }
                }
            ],
            "parameters":{
                "tableList":{
                    "type":"array"
                }
            },
            "annotations":[

            ]
        }
    }
   ```

2. Run the **Set-AzDataFactoryV2Pipeline** cmdlet to create the pipeline IncrementalCopyPipeline.

   ```powershell
   Set-AzDataFactoryV2Pipeline -DataFactoryName $dataFactoryName -ResourceGroupName $resourceGroupName -Name "IncrementalCopyPipeline" -File ".\IncrementalCopyPipeline.json"
   ```

   Here is the sample output:

   ```output
    PipelineName      : IncrementalCopyPipeline
    ResourceGroupName : <ResourceGroupName>
    DataFactoryName   : <DataFactoryName>
    Activities        : {IterateSQLTables}
    Parameters        : {[tableList, Microsoft.Azure.Management.DataFactory.Models.ParameterSpecification]}
   ```
