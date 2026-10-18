---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_bicep"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-bicep"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create an Azure Data Factory using Bicep

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-bicep)

<!-- explainer:start -->
> **From Microsoft Learn** - Create a sample Azure Data Factory pipeline using Bicep.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-bicep](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-bicep); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This quickstart describes how to use Bicep to create an Azure data factory. The pipeline you create in this data factory **copies** data from one folder to another folder in an Azure blob storage. For a tutorial on how to **transform** data using Azure Data Factory, see [Tutorial: Transform data using Spark](<../07_Mapping_Data_Flows_and_Transforms/transform_data_using_spark.md>).

> **Note**
> This article doesn't provide a detailed introduction of the Data Factory service. For an introduction to the Azure Data Factory service, see [Introduction to Azure Data Factory](<../01_Overview_and_Migration/introduction/_index.md>).

## Prerequisites

### Azure subscription

If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

## Review the Bicep file

The Bicep file used in this quickstart is from [Azure Quickstart Templates](https://azure.microsoft.com/resources/templates/data-factory-v2-blob-to-blob-copy/).

There are several Azure resources defined in the Bicep file:

- [Microsoft.Storage/storageAccounts](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/storageaccounts): Defines a storage account.
- [Microsoft.DataFactory/factories](https://learn.microsoft.com/en-us/azure/templates/microsoft.datafactory/factories): Create an Azure Data Factory.
- [Microsoft.DataFactory/factories/linkedServices](https://learn.microsoft.com/en-us/azure/templates/microsoft.datafactory/factories/linkedservices): Create an Azure Data Factory linked service.
- [Microsoft.DataFactory/factories/datasets](https://learn.microsoft.com/en-us/azure/templates/microsoft.datafactory/factories/datasets): Create an Azure Data Factory dataset.
- [Microsoft.DataFactory/factories/pipelines](https://learn.microsoft.com/en-us/azure/templates/microsoft.datafactory/factories/pipelines): Create an Azure Data Factory pipeline.

## Create a file

Open a text editor such as **Notepad**, and create a file named **emp.txt** with the following content:

```emp.txt
John, Doe
Jane, Doe
```

Save the file locally. You'll use it later in the quickstart.

## Deploy the Bicep file

1. Save the Bicep file from [Azure Quickstart Templates](https://azure.microsoft.com/resources/templates/data-factory-v2-blob-to-blob-copy/) as **main.bicep** to your local computer.
1. Deploy the Bicep file using either Azure CLI or Azure PowerShell.

    # [CLI](#tab/CLI)

    ```azurecli
    az group create --name exampleRG --location eastus
    az deployment group create --resource-group exampleRG --template-file main.bicep
    ```

    # [PowerShell](#tab/PowerShell)

    ```azurepowershell
    New-AzResourceGroup -Name exampleRG -Location eastus
    New-AzResourceGroupDeployment -ResourceGroupName exampleRG -TemplateFile ./main.bicep
    ```

    ---

    When the deployment finishes, you should see a message indicating the deployment succeeded.

## Review deployed resources

Use the Azure CLI or Azure PowerShell to list the deployed resources in the resource group.

**CLI**

```azurecli-interactive
az resource list --resource-group exampleRG
```

**PowerShell**

```azurepowershell-interactive
Get-AzResource -ResourceGroupName exampleRG
```

---

You can also use the Azure portal to review the deployed resources.

1. Sign in to the Azure portal.
1. Navigate to your resource group.
1. You'll see your resources listed. Select each resource to see an overview.

## Upload a file

Use the Azure portal to upload the **emp.txt** file.

1. Navigate to your resource group and select the storage account created. Then, select the **Containers** tab on the left panel.

    ![Containers tab](<../_media/data_factory_containers_bicep_257c86.png>)

2. On the **Containers** page, select the blob container created. The name is in the format - blob\<uniqueid\>.

    ![Blob container](<../_media/data_factory_bicep_blob_container_155ca1.png>)

3. Select **Upload**, and then select the **Files** box icon in the right pane. Navigate to and select the **emp.txt** file that you created earlier.

4. Expand the **Advanced** heading.

5. In the **Upload to folder** box, enter *input*.

6. Select the **Upload** button. You should see the **emp.txt** file and the status of the upload in the list.

7. Select the **Close** icon (an **X**) to close the **Upload blob** page.

    ![Upload file to input folder](<../_media/data_factory_bicep_upload_blob_file_867a88.png>)

Keep the container page open because you can use it to verify the output at the end of this quickstart.

## Start trigger

1. Navigate to the resource group page, and select the data factory you created.

2. Select **Open** on the **Open Azure Data Factory Studio** tile.

    ![Author & Monitor](<../_media/data_factory_open_tile_bicep_31e5df.png>)

3. Select the **Author** tab ![](<../_media/data_factory_author_bicep_8ed5db.png>).

4. Select the pipeline created: **ArmtemplateSampleCopyPipeline**.

    ![Bicep pipeline](<../_media/data_factory_bicep_pipelines_2382c8.png>)

5. Select **Add Trigger** > **Trigger Now**.

    ![Trigger](<../_media/data_factory_trigger_now_bicep_000ad9.png>)

6. In the right pane under **Pipeline run**, select **OK**.

## Monitor the pipeline

1. Select the **Monitor** tab. 

2. You see the activity runs associated with the pipeline run. In this quickstart, the pipeline only has one activity of type **Copy**. You should see a run for that activity.

    ![Successful run](<../_media/data_factory_bicep_successful_run_c51027.png>)

## Verify the output file

The pipeline automatically creates an output folder in the blob container. It then copies the **emp.txt** file from the input folder to the output folder.

1. On the **Containers** page in the Azure portal, select **Refresh** to see the output folder.

2. Select **output** in the folder list.

3. Confirm that the **emp.txt** is copied to the output folder.

    ![Output](<../_media/data_factory_bicep_output_40d922.png>)

## Clean up resources

When no longer needed, use the Azure CLI or Azure PowerShell to delete the resource group and all of its resources.

**CLI**

```azurecli-interactive
az group delete --name exampleRG
```

**PowerShell**

```azurepowershell-interactive
Remove-AzResourceGroup -Name exampleRG
```

---

You can also use the Azure portal to delete the resource group.

1. In the Azure portal, navigate to your resource group.
1. Select **Delete resource group**.
1. A tab will appear. Enter the resource group name and select **Delete**.

## Related content

In this quickstart, you created an Azure Data Factory using Bicep and validated the deployment. To learn more about Azure Data Factory and Bicep, continue on to the articles below.

- [Azure Data Factory documentation](https://learn.microsoft.com/en-us/azure/data-factory/index.yml)
- Learn more about [Bicep](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/bicep/overview)
