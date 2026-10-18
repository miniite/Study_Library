---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_data_tool_metadata_driven/01_Create_metadata_driven_copy_jobs_f"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool-metadata-driven"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build large-scale data copy pipelines with metadata-driven approach in copy data tool - Create metadata-driven copy jobs from copy data tool

[← overview](<_index.md>) · [Update control table by copy data tool →](<02_Update_control_table_by_copy_data.md>) · section 1/4 of [Build large-scale data copy pipelines with metadata-driven approach in copy data tool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Provides information about the metadata-driven approach in ADF copy data tool
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool-metadata-driven](https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool-metadata-driven); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Select **Metadata-driven copy task** in copy data tool.

   You need to input the connection and table name of your control table, so that the generated pipeline will read metadata from that.

   ![Select task type](<../../_media/select_task_type_23fe7f.png>)

2. Input the **connection of your source database**. You can use [parameterized linked service](<../../06_Control_Flow_Parameters_and_Triggers/parameterize_linked_services.md>) as well.

   ![Select parameterized linked service](<../../_media/select_parameterized_linked_service_4463ca.png>)

3. Select the **table name** to copy.

   ![Select table](<../../_media/select_table_41b13f.png>)

   > **Note**
   > If you select tabular data store, you will have chance to further select either full load or delta load in the next page. If you select storage store, you can further select full load only in the next page. Incrementally loading new files only from storage store is currently not supported.  

4. Choose **loading behavior**.
   >**Tip**
   >If you want to do full copy on all the tables, select **Full load all tables**. If you want to do incremental copy, you can select **configure for each table individually**, and select **Delta load** as well as watermark column name & value to start for each table. 

5. Select **Destination data store**. 

6. In **Settings** page, You can decide the max number of copy activities to copy data from your source store concurrently via **Number of concurrent copy tasks**. The default value is 20. 

   ![Settings page](<../../_media/settings_5bb99c.png>)

7. After pipeline deployment, you can copy or download the SQL scripts from UI for creating control table and store procedure. 

   ![Download scripts](<../../_media/download_scripts_72ff60.png>)

   You will see two SQL scripts.
   
    - The first SQL script is used to create two control tables. The main control table stores the table list, file path or copy behaviors. The connection control table stores the connection value of your data store if you used parameterized linked service.  
    - The second SQL script is used to create a store procedure. It is used to update the watermark value in main control table when the incremental copy jobs complete every time. 

8. Open **SSMS** to connect to your control table server, and run the two SQL scripts to create control tables and store procedure.

   ![Create control table script](<../../_media/create_control_table_script_465cb8.png>)

9. Query the main control table and connection control table to review the metadata in it.

   **Main control table**
   ![Query control table script1](<../../_media/query_control_table_63de87.png>)

   **Connection control table**
   ![Query control table script2](<../../_media/query_connection_control_table_3bc3c3.png>)

10. Go back to ADF portal to view and debug pipelines. You will see a folder created by naming "MetadataDrivenCopyTask_###_######". **Click** the pipeline naming with "MetadataDrivenCopyTask_###_TopLevel" and click **debug run**. 

    You are required to input the following parameters:
   
    | Parameters name | Description | 
    |:--- |:--- |
    |MaxNumberOfConcurrentTasks |You can always change the max number of concurrent copy activities run before pipeline run. The default value will be the one you input in copy data tool. |
    |MainControlTableName | You can always change the main control table name, so the pipeline will get the metadata from that table before run.  |
    |ConnectionControlTableName |You can always change the connection control table name (optional), so the pipeline will get the metadata related to data store connection before run. |
    |MaxNumberOfObjectsReturnedFromLookupActivity |In order to avoid reaching the limit of output lookup activity, there is a way to define the max number of objects returned by lookup activity. In most cases, the default value is not required to be changed.  |
    |windowStart |When you input dynamic value (for example, yyyy/mm/dd) as folder path, the parameter is used to pass the current trigger time to pipeline in order to fill the dynamic folder path. When the pipeline is triggered by schedule trigger or tumbling windows trigger, users do not need to input the value of this parameter. Sample value: 2021-01-25T01:49:28Z | 
   

11. Enable the trigger to operationalize the pipelines.

    ![Enable trigger](<../../_media/enable_trigger_71141e.png>)
