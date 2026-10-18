---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_track_33a843/08_Create_a_pipeline_for_the_full_cop"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from Azure SQL Database to Azure Blob Storage using change tracking information using PowerShell - Create a pipeline for the full copy

[← Create datasets](<07_Create_datasets.md>) · [Create a pipeline for the delta copy →](<09_Create_a_pipeline_for_the_delta_co.md>) · section 8/9 of [Incrementally load data from Azure SQL Database to Azure Blob Storage using change tracking information using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - In this tutorial, you create an Azure Data Factory pipeline that copies delta data incrementally from multiple tables in a SQL Server database to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a pipeline with a copy activity that copies the entire data from the source data store (Azure SQL Database) to the destination data store (Azure Blob Storage).

1. Create a JSON file: FullCopyPipeline.json in same folder with the following content:

    ```json
    {
        "name": "FullCopyPipeline",
        "properties": {
            "activities": [{
                "name": "FullCopyActivity",
                "type": "Copy",
                "typeProperties": {
                    "source": {
                        "type": "SqlSource"
                    },
                    "sink": {
                        "type": "BlobSink"
                    }
                },

                "inputs": [{
                    "referenceName": "SourceDataset",
                    "type": "DatasetReference"
                }],
                "outputs": [{
                    "referenceName": "SinkDataset",
                    "type": "DatasetReference"
                }]
            }]
        }
    }
    ```
2. Run the Set-AzDataFactoryV2Pipeline cmdlet to create the pipeline: FullCopyPipeline.

   ```powershell
    Set-AzDataFactoryV2Pipeline -DataFactoryName $dataFactoryName -ResourceGroupName $resourceGroupName -Name "FullCopyPipeline" -File ".\FullCopyPipeline.json"
   ```

   Here is the sample output:

   ```console
    PipelineName      : FullCopyPipeline
    ResourceGroupName : ADFTutorialResourceGroup
    DataFactoryName   : IncCopyChgTrackingDF
    Activities        : {FullCopyActivity}
    Parameters        :
   ```

### Run the full copy pipeline
Run the pipeline: **FullCopyPipeline** by using **Invoke-AzDataFactoryV2Pipeline** cmdlet.

```powershell
Invoke-AzDataFactoryV2Pipeline -PipelineName "FullCopyPipeline" -ResourceGroup $resourceGroupName -dataFactoryName $dataFactoryName        
```

### Monitor the full copy pipeline

1. Log in to [Azure portal](https://portal.azure.com).
2. Click **All services**, search with the keyword `data factories`, and select **Data factories**.

    ![Data factories menu](<../../_media/monitor_data_factories_menu_1_d3e591.png>)
3. Search for **your data factory** in the list of data factories, and select it to launch the Data factory page.

    ![Search for your data factory](<../../_media/monitor_search_data_factory_2_b74639.png>)
4. In the Data factory page, click **Monitor & Manage** tile.

    ![Monitor & Manage tile](<../../_media/monitor_monitor_manage_tile_3_a9c5d6.png>)    
5. The **Data Integration Application** launches in a separate tab. You can see all the **pipeline runs** and their statuses. Notice that in the following example, the status of the pipeline run is **Succeeded**. You can check parameters passed to the pipeline by clicking link in the **Parameters** column. If there was an error, you see a link in the **Error** column. Click the link in the **Actions** column.

    ![Screenshot shows pipeline runs for a data factory.](<../../_media/monitor_pipeline_runs_4_b61c2c.png>)    
6. When you click the link in the **Actions** column, you see the following page that shows all the **activity runs** for the pipeline.

    ![Screenshot shows activity runs for a data factory with the Pipelines link called out.](<../../_media/monitor_activity_runs_5_99fdcc.png>)
7. To switch back to the **Pipeline runs** view, click **Pipelines** as shown in the image.

### Review the results
You see a file named `incremental-<GUID>.txt` in the `incchgtracking` folder of the `adftutorial` container.

![Output file from full copy](<../../_media/full_copy_output_file_735cb0.png>)

The file should have the data from your database:

```
1,aaaa,21
2,bbbb,24
3,cccc,20
4,dddd,26
5,eeee,22
```

## Add more data to the source table

Run the following query against your database to add a row and update a row.

```sql
INSERT INTO data_source_table
(PersonID, Name, Age)
VALUES
(6, 'new','50');

UPDATE data_source_table
SET [Age] = '10', [name]='update' where [PersonID] = 1

```
