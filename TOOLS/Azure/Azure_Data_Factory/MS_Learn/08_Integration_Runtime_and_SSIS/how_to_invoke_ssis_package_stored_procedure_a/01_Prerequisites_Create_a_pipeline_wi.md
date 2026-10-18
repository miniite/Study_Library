---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_stored_procedure_a/01_Prerequisites_Create_a_pipeline_wi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-stored-procedure-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run an SSIS package with the Stored Procedure activity - Prerequisites + Create a pipeline with stored procedure activity

[← overview](<_index.md>) · [Azure PowerShell →](<02_Azure_PowerShell.md>) · section 1/3 of [Run an SSIS package with the Stored Procedure activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - This article describes how to run a SQL Server Integration Services (SSIS) package in an Azure Data Factory pipeline by using the Stored Procedure Activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-stored-procedure-activity](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-stored-procedure-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

### Azure SQL Database 
The walk through in this article uses Azure SQL Database to host the SSIS catalog. You can also use Azure SQL Managed Instance.

### Data Factory
You will need an instance of Azure Data Factory to implement this walk through. If you do not have one already provisioned, you can follow the steps in [Quickstart: Create a data factory by using the Azure portal and Azure Data Factory Studio](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal).

### Azure-SSIS integration runtime
Finally, you will also require an Azure-SSIS integration runtime if you don't have one by following the step-by-step instruction in the [Tutorial: Deploy SSIS packages](<../../03_Tutorials/tutorial_deploy_ssis_packages_azure/_index.md>).

In this step, you use the Data Factory UI to create a pipeline.  If you have not navigated to the Azure Data Factory Studio already, open your data factory in the Azure portal and click the **Open Azure Data Factory Studio** button to open it.



Next, you will add a stored procedure activity to a new pipeline and configure it to run the SSIS package by using the sp_executesql stored procedure. 

1. In the home page, click **Orchestrate**: 

   ![Screenshot that shows the Orchestrate button on the Azure Data Factory home page.](<../../_media/orchestrate_button_c5e887.png>)

2. In the **Activities** toolbox, search for **Stored procedure**, and drag-drop a **Stored procedure** activity to the pipeline designer surface. 

    ![Drag-and-drop stored procedure activity](<../../_media/drag_drop_sproc_activity_23353c.png>)

3. Select the **Stored procedure** activity you just added to the designer surface, and then the **Settings** tab, and click **+ New** beside the **Linked service**. You create a connection to the database in Azure SQL Database that hosts the SSIS Catalog (SSISDB database). 
   
    ![New linked service button](<../../_media/new_linked_service_button_48faf6.png>)

4. In the **New Linked Service** window, do the following steps: 

    1. Select **Azure SQL Database** for **Type**.
    2. Select the **Default** AutoResolveIntegrationRuntime to connect to the Azure SQL Database that hosts the `SSISDB` database.
    3. Select the Azure SQL Database that hosts the SSISDB database for the **Server name** field.
    4. Select **SSISDB** for **Database name**.
    5. For **User name**, enter the name of user who has access to the database.
    6. For **Password**, enter the password of the user. 
    7. Test the connection to the database by clicking **Test connection** button.
    8. Save the linked service by clicking the **Save** button. 

        ![Screenshot that shows the process for adding a new linked service.](<../../_media/azure_sql_database_linked_service_settin_d85e06.png>)

5. Back in the properties window on the **Settings** tab, complete the following steps: 

    1. Select **Edit**. 
    2. For the **Stored procedure name** field, Enter `sp_executesql`. 
    3. Click **+ New** in the **Stored procedure parameters** section. 
    4. For **name** of the parameter, enter **stmt**. 
    5. For **type** of the parameter, enter **String**. 
    6. For **value** of the parameter, enter the following SQL query:

        In the SQL query, specify the right values for the **folder_name**, **project_name**, and **package_name** parameters. 

        ```sql
        DECLARE @return_value INT, @exe_id BIGINT, @err_msg NVARCHAR(150)    EXEC @return_value=[SSISDB].[catalog].[create_execution] @folder_name=N'<FOLDER name in SSIS Catalog>', @project_name=N'<PROJECT name in SSIS Catalog>', @package_name=N'<PACKAGE name>.dtsx', @use32bitruntime=0, @runinscaleout=1, @useanyworker=1, @execution_id=@exe_id OUTPUT    EXEC [SSISDB].[catalog].[set_execution_parameter_value] @exe_id, @object_type=50, @parameter_name=N'SYNCHRONIZED', @parameter_value=1    EXEC [SSISDB].[catalog].[start_execution] @execution_id=@exe_id, @retry_count=0    IF(SELECT [status] FROM [SSISDB].[catalog].[executions] WHERE execution_id=@exe_id)<>7 BEGIN SET @err_msg=N'Your package execution did not succeed for execution ID: ' + CAST(@exe_id AS NVARCHAR(20)) RAISERROR(@err_msg,15,1) END
        ```

        ![Azure SQL Database linked service](<../../_media/stored_procedure_settings_30f6ef.png>)

6. To validate the pipeline configuration, click **Validate** on the toolbar. To close the **Pipeline Validation Report**, click **>>**.

    ![Validate pipeline](<../../_media/validate_pipeline_08ae92.png>)
7. Publish the pipeline to Data Factory by clicking **Publish All** button. 

    ![Publish](<../../_media/publish_all_button_8a6e6d.png>)    

### Run and monitor the pipeline
In this section, you trigger a pipeline run and then monitor it. 

1. To trigger a pipeline run, click **Trigger** on the toolbar, and click **Trigger now**. 

    ![Trigger now](<../../_media/trigger_now_3ee751.png>)

2. In the **Pipeline Run** window, select **Finish**. 
3. Switch to the **Monitor** tab on the left. You see the pipeline run and its status along with other information (such as Run Start time). To refresh the view, click **Refresh**.

    ![Screenshot that shows pipeline runs](<../../_media/pipeline_runs_7758be.png>)

3. Click **View Activity Runs** link in the **Actions** column. You see only one activity run as the pipeline has only one activity (stored procedure activity).

    ![Screenshot that shows activity runs](<../../_media/activity_runs_1a08e7.png>)

4. You can run the following **query** against the SSISDB database in SQL Database to verify that the package executed. 

    ```sql
    select * from catalog.executions
    ```

    ![Verify package executions](<../../_media/verify_package_executions_e6c774.png>)

> **Note**
> You can also create a scheduled trigger for your pipeline so that the pipeline runs on a schedule (hourly, daily, etc.). For an example, see [Create a data factory - Data Factory UI](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal#trigger-the-pipeline-on-a-schedule).
