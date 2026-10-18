---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/02_Quickstarts/quickstart_get_started"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/02_Quickstarts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-get-started"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Azure Data Factory

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-get-started)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started with your first data factory to copy data from one Azure Blob Storage folder to another.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-get-started](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Welcome to Azure Data Factory! This article helps you create your first data factory and pipeline within five minutes.

The Azure Resource Manager template (ARM template) in this article creates and configures everything you need. Then you can go to your demo data factory and trigger the pipeline, which moves some sample data from one Azure Blob Storage folder to another.

## Prerequisites

If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

## Video summary

The following video provides a walkthrough of the sample in this article:

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=0550df36-bfe6-407b-b00b-1b60fa700e94]

## Step 1: Use the demo to create resources

In this demo scenario, you use the [copy activity](<../05_Connectors_and_Data_Movement/copy_activity_overview/_index.md>) in a data factory to copy a blob named `moviesDB2.csv` from an input folder in Azure Blob Storage to an output folder. In a real-world scenario, this copy operation could be between any of the many supported data sources and sinks available in Azure Data Factory. It could also involve transformations in the data.

1. Select the following button.

   [![Try your first data factory demo](<../_media/try_it_now_94a83f.png>)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2Fazure-quickstart-templates%2Fmaster%2Fquickstarts%2Fmicrosoft.datafactory%2Fdata-factory-get-started%2Fazuredeploy.json)

   Selecting the button creates the following Azure resources:

   - An Azure Data Factory account
   - A data factory that contains a pipeline with one copy activity
   - An Azure Blob Storage account with [moviesDB2.csv](https://raw.githubusercontent.com/kromerm/adfdataflowdocs/master/sampledata/moviesDB2.csv) uploaded into an input folder as a source
   - A linked service to connect the data factory to Blob Storage

1. You're directed to the configuration page to deploy the template. On this page:

   1. For **Resource group**, select **Create new** to create a resource group. You can leave all the other values with their defaults.

   1. Select **Review + create**, and then select **Create** to deploy the resources.

   ![Screenshot of the page for deploying a template for the creation of resources.](<../_media/deploy_template_b9a6ab.png>)

> **Note**
> You need to assign a role to a managed identity when you deploy the template. This step requires the Owner, User Access Administrator, or Managed Identity Operator role.

All the resources in this demo are created in the new resource group, so you can easily clean them up later.

## Step 2: Review deployed resources

1. In the message that shows successful completion of your deployment, select **Go to resource group**.

   ![Screenshot of the Azure portal page that shows successful deployment of the demo template.](<../_media/deployment_complete_b263ce.png>)

1. The resource group includes the new data factory, Blob Storage account, and managed identity that the deployment created. Select the data factory in the resource group to view it.

   ![Screenshot of the contents of the resource group created for the demo, with the data factory highlighted.](<../_media/resource_group_contents_dbd7d2.png>)

1. Select the **Launch studio** button.

   ![Screenshot of the Azure portal that shows details for the newly created data factory, with the button for opening Azure Data Factory Studio highlighted.](<../_media/launch_adf_studio_714d13.png>)

1. In Azure Data Factory Studio:

   1. Select the **Author** tab <img src="media/quickstart-get-started/author-button.png" alt="Author tab"/>.
   1. Select the pipeline that the template created.
   1. Check the source data by selecting **Open**.

   ![Screenshot of Azure Data Factory Studio that shows the pipeline created by the template.](<../_media/view_pipeline_ca22ed.png>)

1. In the source dataset, select **Browse** to view the input file created for the demo.

   ![Screenshot of the source dataset, with the Browse button highlighted.](<../_media/source_dataset_browse_18def2.png>)

   Note the `moviesDB2.csv` file, which is already uploaded into the input folder.

   ![Screenshot of the contents of the input folder, showing the input file used in the demo.](<../_media/input_contents_74351f.png>)

## Step 3: Trigger the demo pipeline to run

1. Select **Add trigger**, and then select **Trigger now**.

   ![Screenshot of the button for the triggering the demo pipeline to run.](<../_media/trigger_now_e1798a.png>)
1. On the right pane, under **Pipeline run**, select **OK**.

## Monitor the pipeline

1. Select the **Monitor** tab <img src="media/quickstart-get-started/monitor-button.png" alt="Monitor tab"/>. This tab provides an overview of your pipeline runs, including the start time and status.
  
   ![Screenshot of the tab for monitoring pipeline runs in a data factory.](<../_media/monitor_overview_18de59.png>)

1. In this quickstart, the pipeline has only one activity type: **Copy data**. Select the pipeline name to view the details of the copy activity's run results.

   ![Screenshot of the run results of a copy activity on the tab for monitoring a data factory.](<../_media/copy_activity_run_results_edc528.png>)

1. Select the **Details** icon to display the detailed copy process. In the results, the **Data read** and **Data written** sizes are the same, and the activity read and wrote one file. This information proves that Azure Data Factory successfully copied all the data to the destination.

   ![Screenshot of detailed run results for a copy activity.](<../_media/copy_activity_detailed_run_results_1b5a31.png>)

## Clean up resources

You can clean up all the resources that you created in this article in either of two ways:

- You can [delete the entire Azure resource group](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/delete-resource-group), which includes all the resources created in it.
- If you want to keep some resources intact, go to the resource group and delete only the specific resources that you want to remove.

  For example, if you're using this template to create a data factory for use in another tutorial, you can delete the other resources but keep only the data factory.

## Related content

In this article, you created a data factory that contained a pipeline with a copy activity. To learn more about Azure Data Factory, continue on to the following article and training module:

- [Quickstart: Use the copy data tool in the Azure Data Factory Studio to copy data](<quickstart_hello_world_copy_data_tool.md>)
- [Training module: Introduction to Azure Data Factory](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-data-factory/)
