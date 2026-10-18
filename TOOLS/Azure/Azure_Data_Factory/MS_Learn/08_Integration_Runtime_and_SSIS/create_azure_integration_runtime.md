---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_azure_integration_runtime"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-azure-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to create and configure Azure Integration Runtime

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-integration-runtime)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create Azure integration runtime in Azure Data Factory and Azure Synapse Analytics, which is used to copy data and dispatch transform activities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-azure-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

The Integration Runtime (IR) is the compute infrastructure used by Azure Data Factory and Synapse pipelines to provide data integration capabilities across different network environments. For more information about IR, see [Integration runtime](<concepts_integration_runtime/_index.md>).

Azure IR provides a fully managed compute to natively perform data movement and dispatch data transformation activities to compute services like HDInsight. It's hosted in Azure environment and supports connecting to resources in public network environment with public accessible endpoints.

This document introduces how you can create and configure Azure Integration Runtime. 

## Default Azure IR
By default, each data factory or Synapse workspace has an Azure IR in the backend that supports  operations on cloud data stores and compute services in public network. The location of that Azure IR is autoresolve. If **connectVia** property isn't specified in the linked service definition, the default Azure IR is used. You only need to explicitly create an Azure IR when you would like to explicitly define the location of the IR, or if you would like to virtually group the activity executions on different IRs for management purpose. 

## Create Azure IR

To create and set up an Azure IR, you can use the following procedures.

### Create an Azure IR via Azure PowerShell
Integration Runtime can be created using the **Set-AzDataFactoryV2IntegrationRuntime** PowerShell cmdlet. To create an Azure IR, you specify the name, location, and type to the command. Here's a sample command to create an Azure IR with location set to "West Europe":

```powershell
Set-AzDataFactoryV2IntegrationRuntime -DataFactoryName "SampleV2DataFactory1" -Name "MySampleAzureIR" -ResourceGroupName "ADFV2SampleRG" -Type Managed -Location "West Europe"
```
For Azure IR, the type must be set to **Managed**. You don't need to specify compute details because it's fully managed elastically in cloud. Specify compute details like node size and node count when you would like to create Azure-SSIS IR. For more information, see [Create and Configure Azure-SSIS IR](<create_azure_ssis_integration_runtime.md>).

You can configure an existing Azure IR to change its location using the Set-AzDataFactoryV2IntegrationRuntime PowerShell cmdlet. For more information about the location of an Azure IR, see [Introduction to integration runtime](<concepts_integration_runtime/_index.md>).

### Create an Azure IR via UI
Use the following steps to create an Azure IR using UI.

1. On the home page for the service, select the [Manage tab](<../13_Authoring_Deployment_and_Scenarios/author_management_hub.md>) from the leftmost pane.

    # [Azure Data Factory](#tab/data-factory)

    ![Screenshot showing the home page Manage button.](<../_media/get_started_page_manage_button_ad13ee.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot showing the home page Manage button.](<../_media/get_started_page_manage_button_synapse_f9736a.png>)

    ---
       
1. Select **Integration runtimes** on the left pane, and then select **+New**.

    # [Azure Data Factory](#tab/data-factory)
    
    ![Screenshot that highlights integration runtimes in the left pane and the +New button.](<../_media/manage_new_integration_runtime_505242.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Screenshot that highlights integration runtimes in the left pane and the +New button.](<../_media/manage_new_integration_runtime_synapse_b61bab.png>)
    
    ---

1. On the **Integration runtime setup** page, select **Azure, Self-Hosted**, and then select **Continue**.
   ![Screenshot showing the Azure self-hosted integration runtime option.](<../_media/integration_runtime_setup_827240.png>) 
1. On the following page, select **Azure** to create an Azure IR, and then select **Continue**.
   ![Screenshot that shows create an Azure integration runtime.](<../_media/new_azure_integration_runtime_d6875a.png>)
1. Enter a name for your Azure IR, and select **Create**.
   ![Screenshot that shows the final step to create the Azure integration runtime.](<../_media/create_azure_integration_runtime_9188fa.png>)
1. You see a pop-up notification when the creation completes. On the **Integration runtimes** page, make sure that you see the newly created IR in the list.
   ![Screenshot showing the Azure integration runtime in the list.](<../_media/integration_runtime_in_the_list_001f5e.png>)
1. You can repair Azure integration runtime by clicking **repair** button if the status is shown as **Limited**.
![Screenshot showing the Azure integration runtime repair.](<../_media/repair_azure_integration_runtime_b88e1e.png>)

> **Note**
> If you want to enable managed virtual network on Azure IR, please see [How to enable managed virtual network](<../12_Security/managed_virtual_network_private_endpoint/_index.md>)

## Use Azure IR

Once an Azure IR is created, you can reference it in your Linked Service definition. Below is a sample of how you can reference the Azure Integration Runtime created above from an Azure Storage Linked Service:

```json
{
    "name": "MyStorageLinkedService",
    "properties": {
      "type": "AzureStorage",
      "typeProperties": {
        "connectionString": "DefaultEndpointsProtocol=https;AccountName=myaccountname;AccountKey=..."
      },
      "connectVia": {
        "referenceName": "MySampleAzureIR",
        "type": "IntegrationRuntimeReference"
      }   
    }
}

```

## Related content
See the following articles on how to create other types of integration runtimes:

- [Create self-hosted integration runtime](<create_self_hosted_integration_runtime/_index.md>)
- [Create Azure-SSIS integration runtime](<create_azure_ssis_integration_runtime.md>)
