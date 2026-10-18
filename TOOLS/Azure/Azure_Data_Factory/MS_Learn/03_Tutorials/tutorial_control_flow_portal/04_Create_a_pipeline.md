---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_control_flow_portal/04_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data and send email notifications on success and failure - Create a pipeline

[← Create a data factory](<03_Create_a_data_factory.md>) · [Trigger a pipeline run that succeeds →](<05_Trigger_a_pipeline_run_that_succee.md>) · section 4/6 of [Copy data and send email notifications on success and failure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to control flow of data in Azure Data Factory pipeline by using the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-control-flow-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a pipeline with one Copy activity and two Web activities. You use the following features to create the pipeline:

- Parameters for the pipeline that are access by datasets.
- Web activity to invoke logic apps workflows to send success/failure emails.
- Connecting one activity with another activity (on success and failure)
- Using output from an activity as an input to the subsequent activity

1. In the home page of Data Factory UI, click the **Orchestrate** tile.  

   ![Shows a screenshot of the data factory home page with the Orchestrate tile highlighted.](<../../_media/orchestrate_93a646.png>)

1. In the properties window for the pipeline, switch to the **Parameters** tab, and use the **New** button to add the following three parameters of type String: sourceBlobContainer, sinkBlobContainer, and receiver.

    - **sourceBlobContainer** - parameter in the pipeline consumed by the source blob dataset.
    - **sinkBlobContainer** - parameter in the pipeline consumed by the sink blob dataset
    - **receiver** - this parameter is used by the two Web activities in the pipeline that send success or failure emails to the receiver whose email address is specified by this parameter.

   ![Shows a screenshot of the New pipeline menu.](<../../_media/pipeline_parameters_2ef5ba.png>)
1. In the **Activities** toolbox, search for **Copy** and drag-drop the **Copy** activity to the pipeline designer surface.

   ![Shows a screenshot demonstrating how to drag and drop the copy activity onto the pipeline designer.](<../../_media/drag_drop_copy_activity_d9068d.png>)
1. Select the **Copy** activity you dragged onto the pipeline designer surface. In the **Properties** window for the **Copy** activity at the bottom, switch to the **Source** tab, and click **+ New**. You create a source dataset for the copy activity in this step.

   ![Screenshot that shows how to create a source dataset for the copy activity.](<../../_media/new_source_dataset_button_53c9fc.png>)
1. In the **New Dataset** window, select the **Azure** tab at the top, and then choose **Azure Blob Storage**, and select **Continue**.

   ![Shows a screenshot of the select Azure Blob Storage button.](<../../_media/select_azure_blob_storage_6939fc.png>)

1. In the **Select format** window, choose **DelimitedText** and select **Continue**.

    ![Shows a screenshot of the &quot;Select Format&quot; window with the DelimitedText format highlighted.](<../../_media/select_format_1aff2e.png>)

1. You see a new **tab** titled **Set properties**. Change the name of the dataset to **SourceBlobDataset**.  Select the **Linked Service** dropdown, and choose **+New** to create a new linked service to your source dataset.

   ![Shows a screenshot of the &quot;Set properties&quot; window for the dataset, with the &quot;+New&quot; button highlighted under the &quot;Linked service&quot; dropdown.**](<../../_media/create_new_linked_service_6fdb40.png>)

1. You will see the **New linked service** window where you can fill out the required properties for the linked service.

   ![Shows a screenshot fo the dataset connection window with the new linked service button highlighted.](<../../_media/new_linked_service_window_c0d62a.png>)

1. In the **New Linked Service** window, complete the following steps:

    1. Enter **AzureStorageLinkedService** for **Name**.
    1. Select your Azure storage account for the **Storage account name**.
    1. Click **Create**.

1. On the **Set properties** window that appears next, select **Open this dataset** to enter a parameterized value for the file name.

   ![Shows a screenshot of the dataset &quot;Set properties&quot; window with the &quot;Open this dataset&quot; link highlighted.](<../../_media/dataset_set_properties_17a469.png>)

1. Enter `@pipeline().parameters.sourceBlobContainer` for the folder and `emp.txt` for the file name.

    ![Shows a screenshot of the source dataset settings.](<../../_media/source_dataset_settings_b3a3dd.png>)

1. Switch back to the **pipeline** tab (or click the pipeline in the treeview on the left), and select the **Copy** activity on the designer. Confirm that your new dataset is selected for **Source Dataset**.
      
   ![Shows a screenshot of the source dataset.](<../../_media/pipeline_source_dataset_selected_dc2edb.png>)

1. In the properties window, switch to the **Sink** tab, and click **+ New** for **Sink Dataset**. You create a sink dataset for the copy activity in this step similar to the way you created the source dataset.

    ![Shows a screenshot of the new sink dataset button](<../../_media/new_sink_dataset_button_0efc8c.png>)
1. In the **New Dataset** window, select **Azure Blob Storage**, and click **Continue**, and then select **DelimitedText** again on the **Select format** window and click **Continue** again.

1. In the **Set properties** page for the dataset, enter **SinkBlobDataset** for **Name**, and select **AzureStorageLinkedService** for **LinkedService**.
1. Expand the Advanced section of the properties page and select **Open this dataset**.
  
1. On the dataset **Connection** tab, edit the **File path**.  Enter `@pipeline().parameters.sinkBlobContainer` for the folder, and `@concat(pipeline().RunId, '.txt')` for the file name. The expression uses the ID of the current pipeline run for the file name. For the supported list of system variables and expressions, see [System variables](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_system_variables.md>) and [Expression language](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/_index.md>).

   ![Shows a screenshot of the Sink dataset settings.](<../../_media/sink_dataset_settings_617d3b.png>)

1. Switch back to the **pipeline** tab at the top. Search for **Web** in the search box, and drag-drop a **Web** activity to the pipeline designer surface. Set the name of the activity to **SendSuccessEmailActivity**. The Web Activity allows a call to any REST endpoint. For more information about the activity, see [Web Activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_web_activity/_index.md>). This pipeline uses a Web Activity to call the Logic Apps email workflow.

    ![Shows a screenshot demonstrating how to drag and drop the first Web activity.](<../../_media/success_web_activity_general_6c4d2b.png>)
1. Switch to the **Settings** tab from the **General** tab, and do the following steps:
    1. For **URL**, specify URL for the logic apps workflow that sends the success email.  
    1. Select **POST** for **Method**.
    1. Click **+ Add header** link in the **Headers** section.
    1. Add a header **Content-Type** and set it to **application/json**.
    1. Specify the following JSON for **Body**.

        ```json
        {
            "message": "@{activity('Copy1').output.dataWritten}",
            "dataFactoryName": "@{pipeline().DataFactory}",
            "pipelineName": "@{pipeline().Pipeline}",
            "receiver": "@pipeline().parameters.receiver"
        }
        ```
        The message body contains the following properties:

       - Message - Passing value of `@{activity('Copy1').output.dataWritten`. Accesses a property of the previous copy activity and passes the value of dataWritten. For the failure case, pass the error output instead of `@{activity('CopyBlobtoBlob').error.message`.
       - Data Factory Name - Passing value of `@{pipeline().DataFactory}` This is a system variable, allowing you to access the corresponding data factory name. For a list of system variables, see [System Variables](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_system_variables.md>) article.
       - Pipeline Name - Passing value of `@{pipeline().Pipeline}`. This is also a system variable, allowing you to access the corresponding pipeline name.
       - Receiver - Passing value of "\@pipeline().parameters.receiver"). Accessing the pipeline parameters.

         ![Shows a screenshot of the settings for the first Web activity.](<../../_media/web_activity1_settings_3683c9.png>)         
1. Connect the **Copy** activity to the **Web** activity by dragging the green checkbox button next to the Copy activity and dropping on the Web activity.

    ![Shows a screenshot demonstrating how to connect the Copy activity with the first Web activity.](<../../_media/connect_copy_web_activity1_c18b5a.png>)
1. Drag-drop another **Web** activity from the Activities toolbox to the pipeline designer surface, and set the **name** to **SendFailureEmailActivity**.

    ![Shows a screenshot of the name of the second Web activity.](<../../_media/web_activity2_name_cf7b74.png>)
1. Switch to the **Settings** tab, and do the following steps:

    1. For **URL**, specify URL for the logic apps workflow that sends the failure email.  
    1. Select **POST** for **Method**.
    1. Click **+ Add header** link in the **Headers** section.
    1. Add a header **Content-Type** and set it to **application/json**.
    1. Specify the following JSON for **Body**.

        ```json
        {
            "message": "@{activity('Copy1').error.message}",
            "dataFactoryName": "@{pipeline().DataFactory}",
            "pipelineName": "@{pipeline().Pipeline}",
            "receiver": "@pipeline().parameters.receiver"
        }
        ```

        ![Shows a screenshot of the settings for the second Web activity.](<../../_media/web_activity2_settings_828774.png>)         
1. Select the red **X** button on the right side of the **Copy** activity in the pipeline designer and drag and drop it onto the **SendFailureEmailActivity** you just created.  

    ![Screenshot that shows how to select Error on the Copy activity in the pipeline designer.](<../../_media/select_copy_failure_link_6ebe16.png>)

1. To validate the pipeline, click **Validate** button on the toolbar. Close the **Pipeline Validation Output** window by clicking the **>>** button.

    ![Shows a screenshot of the Validate pipeline button.](<../../_media/validate_pipeline_3c3270.png>)
1. To publish the entities (datasets, pipelines, etc.) to Data Factory service, select **Publish All**. Wait until you see the **Successfully published** message.

    ![Shows a screenshot of the Publish button in the data factory portal.](<../../_media/publish_button_4d08cb.png>)
