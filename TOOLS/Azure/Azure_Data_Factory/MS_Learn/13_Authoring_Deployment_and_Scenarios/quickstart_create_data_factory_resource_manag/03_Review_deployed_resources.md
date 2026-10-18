---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/03_Review_deployed_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create an Azure Data Factory using ARM template - Review deployed resources

[← Deploy the template](<02_Deploy_the_template.md>) · [Clean up resources →](<04_Clean_up_resources.md>) · section 3/4 of [Quickstart: Create an Azure Data Factory using ARM template](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Create a sample Azure Data Factory pipeline using an Azure Resource Manager template (ARM template).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Select **Go to resource group**.

    ![Resource Group](<../../_media/data_factory_go_to_resource_group_4ff2bf.png>)

2.  Verify your Azure Data Factory is created.
    1. Your Azure Data Factory name is in the format - datafactory\<uniqueid\>.

    ![Sample Data Factory](<../../_media/data_factory_sample_1e9ae3.png>)

2. Verify your storage account is created.
    1. The storage account name is in the format - storage\<uniqueid\>.

    ![Storage Account](<../../_media/data_factory_arm_template_storage_accoun_37c8b8.png>)

3. Select the storage account created and then select **Containers**.
    1. On the **Containers** page, select the blob container you created.
        1. The blob container name is in the format - blob\<uniqueid\>.

    ![Blob container](<../../_media/data_factory_arm_template_blob_container_63c590.png>)

### Upload a file

1. On the **Containers** page, select **Upload**.

2. In the right pane, select the **Files** box, and then browse to and select the **emp.txt** file that you created earlier.

3. Expand the **Advanced** heading.

4. In the **Upload to folder** box, enter *input*.

5. Select the **Upload** button. You should see the **emp.txt** file and the status of the upload in the list.

6. Select the **Close** icon (an **X**) to close the **Upload blob** page.

    ![Upload file to input folder](<../../_media/data_factory_arm_template_upload_blob_fi_7b35b2.png>)

Keep the container page open, because you can use it to verify the output at the end of this quickstart.

### Start Trigger

1. Navigate to the **Data factories** page, and select the data factory you created.

2. Select **Open** on the **Open Azure Data Factory Studio** tile.

    ![Author & Monitor](<../../_media/data_factory_open_tile_f28763.png>)

2. Select the **Author** tab ![](<../../_media/data_factory_author_078c06.png>).

3. Select the pipeline created - ArmtemplateSampleCopyPipeline.

    ![ARM template pipeline](<../../_media/data_factory_arm_template_pipelines_41955b.png>)

4. Select **Add Trigger** > **Trigger Now**.

    ![Trigger](<../../_media/data_factory_trigger_now_117f92.png>)

5. In the right pane under **Pipeline run**, select **OK**.

### Monitor the pipeline

1. Select the **Monitor** tab ![](<../../_media/data_factory_monitor_ab9a7b.png>).

2. You see the activity runs associated with the pipeline run. In this quickstart, the pipeline has only one activity of type: Copy. As such, you see a run for that activity.

    ![Successful run](<../../_media/data_factory_arm_template_successful_run_6cbad3.png>)

### Verify the output file

The pipeline automatically creates an output folder in the blob container. Then, it copies the emp.txt file from the input folder to the output folder.

1. In the Azure portal, on the **Containers** page, select **Refresh** to see the output folder.

2. Select **output** in the folder list.

3. Confirm that the **emp.txt** is copied to the output folder.

    ![Output](<../../_media/data_factory_arm_template_output_cabfcb.png>)
