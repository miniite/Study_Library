---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_office_365_data"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-office-365-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data from Microsoft 365 (Office 365) by using Azure Data Factory

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/load-office-365-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Azure Data Factory to copy data from Microsoft 365 (Office 365)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-office-365-data](https://learn.microsoft.com/en-us/azure/data-factory/load-office-365-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article shows you how to use the Data Factory _load data from Microsoft 365 (Office 365) into Azure Blob storage_. You can follow similar steps to copy data to Azure Data Lake Gen1 or Gen2. Refer to [Microsoft 365 (Office 365) connector article](<../05_Connectors_and_Data_Movement/connector_office_365/_index.md>) on copying data from Microsoft 365 (Office 365) in general.

## Create a data factory

1. If you have not created your data factory yet, follow the steps in [Quickstart: Create a data factory by using the Azure portal and Azure Data Factory Studio](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal) to create one.  After creating it, browse to the data factory in the Azure portal.

   

1. Select **Open** on the **Open Azure Data Factory Studio** tile to launch the Data Integration application in a separate tab.

## Create a pipeline

1. On the home page, select **Orchestrate**.
 
    ![Screenshot that shows the ADF home page.](<../_media/get_started_page_c2ecf8.png>)

2. In the **General tab** for the pipeline, enter "CopyPipeline" for **Name** of the pipeline.

3. In the Activities tool box > Move & Transform category > drag and drop the **Copy activity** from the tool box to the pipeline designer surface. Specify "CopyFromOffice365ToBlob" as activity name.

> [!Note]
> Please use Azure integration runtime in both source and sink linked services. The self-hosted integration runtime and the managed virtual network integration runtime are not supported. 

### Configure source

1. Go to the pipeline > **Source tab**, select **+ New** to create a source dataset. 

2. In the New Dataset window, select **Microsoft 365 (Office 365)**, and then select **Continue**.
 
3. You are now in the copy activity configuration tab. Select on the **Edit** button next to the Microsoft 365 (Office 365) dataset to continue the data configuration.

    ![Config Microsoft 365 (Office 365) dataset general.](<../_media/transition_to_edit_dataset_d76c6c.png>)
 
4. You see a new tab opened for Microsoft 365 (Office 365) dataset. In the **General tab** at the bottom of the Properties window, enter "SourceOffice365Dataset" for Name.
 
5. Go to the **Connection tab** of the Properties window. Next to the Linked service text box, select **+ New**.

6. In the New Linked Service window, enter "Office365LinkedService" as name, enter the service principal ID and service principal key, then test connection and select **Create** to deploy the linked service.

    ![New Microsoft 365 (Office 365) linked service.](<../_media/new_office_365_linked_service_3eb7dc.png>)
 
7. After the linked service is created, you are back in the dataset settings. Next to **Table**, choose the down-arrow to expand the list of available Microsoft 365 (Office 365) datasets, and choose "BasicDataSet_v0.Message_v0" from the drop-down list:

    ![Config Microsoft 365 (Office 365) dataset table.](<../_media/edit_dataset_b9fa14.png>)

8. Now go back to the **pipeline** > **Source tab** to continue configuring additional properties for Microsoft 365 (Office 365) data extraction.  User scope and user scope filter are optional predicates that you can define to restrict the data you want to extract out of Microsoft 365 (Office 365). See [Microsoft 365 (Office 365) dataset properties](<../05_Connectors_and_Data_Movement/connector_office_365/06_Dataset_properties.md#dataset-properties>) section for how you configure these settings.

9. You are required to choose one of the date filters and provide the start time and end time values.

10. Select on the **Import Schema** tab to import the schema for Message dataset.

    ![Config Microsoft 365 (Office 365) dataset schema.](<../_media/edit_source_properties_bdcbb6.png>)

### Configure sink

1. Go to the pipeline > **Sink tab**, and select **+ New** to create a sink dataset.
 
2. In the New Dataset window, notice that only the supported destinations are selected when copying from Microsoft 365 (Office 365). Select **Azure Blob Storage**, select Binary format, and then select **Continue**.  In this tutorial, you copy Microsoft 365 (Office 365) data into an Azure Blob Storage.

3. Select on **Edit** button next to the Azure Blob Storage dataset to continue the data configuration.

4. On the **General tab** of the Properties window, in Name, enter "OutputBlobDataset".

5. Go to the **Connection tab** of the Properties window. Next to the Linked service text box, select **+ New**.

6. In the New Linked Service window, enter "AzureStorageLinkedService" as name, select "Service Principal" from the dropdown list of authentication methods, fill in the Service Endpoint, Tenant, Service principal ID, and Service principal key, then select Save to deploy the linked service.  Refer [here](<../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>) for how to set up service principal authentication for Azure Blob Storage.

    ![New Blob linked service](<../_media/configure_blob_linked_service_cf5616.png>)

## Validate the pipeline

To validate the pipeline, select **Validate** from the tool bar.

You can also see the JSON code associated with the pipeline by clicking Code on the upper-right.

## Publish the pipeline

In the top toolbar, select **Publish All**. This action publishes entities (datasets, and pipelines) you created to Data Factory.

![Publish changes](<../_media/publish_changes_e7fe94.png>) 

## Trigger the pipeline manually

Select **Add Trigger** on the toolbar, and then select **Trigger Now**. On the Pipeline Run page, select **Finish**. 

## Monitor the pipeline

Go to the **Monitor** tab on the left. You see a pipeline run that is triggered by a manual trigger. You can use links in the **Actions** column to view activity details and to rerun the pipeline.

![Monitor pipeline](<../_media/pipeline_status_c562b4.png>) 

To see activity runs associated with the pipeline run, select the **View Activity Runs** link in the Actions column. In this example, there is only one activity, so you see only one entry in the list. For details about the copy operation, select the **Details** link (eyeglasses icon) in the Actions column.

![Monitor activity](<../_media/activity_status_89212e.png>) 

If this is the first time you are requesting data for this context (a combination of which data table is being access, which destination account is the data being loaded into, and which user identity is making the data access request), you will see the copy activity status as **In Progress**, and only when you select into "Details" link under Actions will you see the status as **RequestingConsent**.  A member of the data access approver group needs to approve the request in the Privileged Access Management before the data extraction can proceed.

_Status as requesting consent:_
![Activity execution details - request consent](<../_media/activity_details_request_consent_434cdf.png>) 

_Status as extracting data:_

![Activity execution details - extract data](<../_media/activity_details_extract_data_a4fea6.png>) 

Once the consent is provided, data extraction will continue and, after some time, the pipeline run will show as succeeded.

![Monitor pipeline - succeeded](<../_media/pipeline_monitoring_succeeded_52e75e.png>) 

Now go to the destination Azure Blob Storage and verify that Microsoft 365 (Office 365) data has been extracted in Binary format.

## Related content

Advance to the following article to learn about Azure Synapse Analytics support: 

> [!div class="nextstepaction"]
>[Microsoft 365 (Office 365) connector](<../05_Connectors_and_Data_Movement/connector_office_365/_index.md>)
