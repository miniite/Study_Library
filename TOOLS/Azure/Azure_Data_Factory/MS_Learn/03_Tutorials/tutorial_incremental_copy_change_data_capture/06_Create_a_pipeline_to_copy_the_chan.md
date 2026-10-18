---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_data_capture/06_Create_a_pipeline_to_copy_the_chan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC) - Create a pipeline to copy the changed data - Configure the tumbling window trigger and CDC window parameters

[← Create a pipeline to copy the changed data](<05_Create_a_pipeline_to_copy_the_chan.md>) · [Create a pipeline to copy the changed data - Monitor the incremental copy pipeline →](<07_Create_a_pipeline_to_copy_the_chan.md>) · section 6/9 of [Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - In this tutorial, you create an Azure Data Factory pipeline that copies delta data incrementally from a table in Azure SQL Managed Instance database to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a tumbling window trigger to run the job on a frequent schedule. You will use the WindowStart and WindowEnd system variables of the tumbling window trigger and pass them as parameters to your pipeline to be used in the CDC query.

1. Navigate to the **Parameters** tab of the **IncrementalCopyPipeline** pipeline and using the **+ New** button add two parameters (**triggerStartTime** and **triggerEndTime**) to the pipeline, which will represent the tumbling window start and end time. For debugging purposes add default values in the format **YYYY-MM-DD HH24:MI:SS.FFF** but ensure the triggerStartTime is not prior to CDC being enabled on the table, otherwise this will result in an error.

    ![Trigger Now menu](<../../_media/incremental_copy_pipeline_parameters_14fa5d.png>)
2. Click on the settings tab of the **Lookup** activity and configure the query to use the start and end parameters. Copy the following into the query:
    ```sql
    @concat('DECLARE @begin_time datetime, @end_time datetime, @from_lsn binary(10), @to_lsn binary(10); 
    SET @begin_time = ''',pipeline().parameters.triggerStartTime,''';
    SET @end_time = ''',pipeline().parameters.triggerEndTime,''';
    SET @from_lsn = sys.fn_cdc_map_time_to_lsn(''smallest greater than or equal'', @begin_time);
    SET @to_lsn = sys.fn_cdc_map_time_to_lsn(''largest less than'', @end_time);
    SELECT count(1) changecount FROM cdc.fn_cdc_get_net_changes_dbo_customers(@from_lsn, @to_lsn, ''all'')')
    ```

3. Navigate to the **Copy** activity in the True case of the **If Condition** activity and click on the **Source** tab. Copy the following into the query:
    ```sql
    @concat('DECLARE @begin_time datetime, @end_time datetime, @from_lsn binary(10), @to_lsn binary(10); 
    SET @begin_time = ''',pipeline().parameters.triggerStartTime,''';
    SET @end_time = ''',pipeline().parameters.triggerEndTime,''';
    SET @from_lsn = sys.fn_cdc_map_time_to_lsn(''smallest greater than or equal'', @begin_time);
    SET @to_lsn = sys.fn_cdc_map_time_to_lsn(''largest less than'', @end_time);
    SELECT * FROM cdc.fn_cdc_get_net_changes_dbo_customers(@from_lsn, @to_lsn, ''all'')')
    ```
4. Click on the **Sink** tab of the **Copy** activity and click **Open** to edit the dataset properties. Click on the **Parameters** tab and add a new parameter called **triggerStart**    

    ![Screenshot shows adding a new parameter to the Parameters tab.](<../../_media/sink_dataset_configuration_2_6c149e.png>)
5. Next, configure the dataset properties to store the data in a **customers/incremental** subdirectory with date-based partitions.
   1. Click on the **Connection** tab of the dataset properties and add dynamic content for both the **Directory** and the **File** sections. 
   2. Enter the following expression in the **Directory** section by clicking on the dynamic content link under the textbox:
    
      ```sql
      @concat('customers/incremental/',formatDateTime(dataset().triggerStart,'yyyy/MM/dd'))
      ```
   3. Enter the following expression in the **File** section. This will create file names based on the trigger start date and time, suffixed with the csv extension:
    
      ```sql
      @concat(formatDateTime(dataset().triggerStart,'yyyyMMddHHmmssfff'),'.csv')
      ```

      ![Sink Dataset Configuration-3](<../../_media/sink_dataset_configuration_3_d4ba62.png>)

   4. Navigate back to the **Sink** settings in **Copy** activity by clicking on the **IncrementalCopyPipeline** tab. 
   5. Expand the dataset properties and enter dynamic content in the triggerStart parameter value with the following expression:

      ```sql
      @pipeline().parameters.triggerStartTime
      ```

     ![Sink Dataset Configuration-4](<../../_media/sink_dataset_configuration_4_0e6f87.png>)

6. Click Debug to test the pipeline and ensure the folder structure and output file is generated as expected. Download and open the file to verify the contents. 

    ![Incremental Copy Debug-3](<../../_media/incremental_copy_pipeline_debug_3_751332.png>)

7. Ensure the parameters are being injected into the query by reviewing the Input parameters of the pipeline run.

    ![Incremental Copy Debug-4](<../../_media/incremental_copy_pipeline_debug_4_446c58.png>)

8. Publish entities (linked services, datasets, and pipelines) to the Data Factory service by clicking the **Publish all** button. Wait until you see the **Publishing succeeded** message.

9. Finally, configure a tumbling window trigger to run the pipeline at a regular interval and set start and end time parameters. 

   1. Click the **Add trigger** button, and select **New/Edit**

   ![Add New Trigger](<../../_media/add_trigger_dad09e.png>)

   2. Enter a trigger name and specify a start time, which is equal to the end time of the debug window above.

   ![Tumbling Window Trigger](<../../_media/tumbling_window_trigger_6a172c.png>)

   3. On the next screen, specify the following values for the start and end parameters respectively.

      ```sql
      @formatDateTime(trigger().outputs.windowStartTime,'yyyy-MM-dd HH:mm:ss.fff')
      @formatDateTime(trigger().outputs.windowEndTime,'yyyy-MM-dd HH:mm:ss.fff')
      ```

      ![Tumbling Window Trigger-2](<../../_media/tumbling_window_trigger_2_b74909.png>)

> **Note**
> The trigger will only run once it has been published. Additionally the expected behavior of tumbling window is to run all historical intervals from the start date until now. More information regarding tumbling window triggers can be found [here](<../../06_Control_Flow_Parameters_and_Triggers/how_to_create_tumbling_window_trigger/_index.md>). 

10. Using **SQL Server Management Studio** make some additional changes to the customer table by running the following SQL:

    ```sql
    insert into customers (customer_id, first_name, last_name, email, city) values (4, 'Farlie', 'Hadigate', 'fhadigate3@zdnet.com', 'Reading');
    insert into customers (customer_id, first_name, last_name, email, city) values (5, 'Anet', 'MacColm', 'amaccolm4@yellowbook.com', 'Portsmouth');
    insert into customers (customer_id, first_name, last_name, email, city) values (6, 'Elonore', 'Bearham', 'ebearham5@ebay.co.uk', 'Portsmouth');
    update customers set first_name='Elon' where customer_id=6;
    delete from customers where customer_id=5;
    ```
11. Click the **Publish all** button. Wait until you see the **Publishing succeeded** message.  

12. After a few minutes the pipeline will have triggered and a new file will have been loaded into Azure Storage
