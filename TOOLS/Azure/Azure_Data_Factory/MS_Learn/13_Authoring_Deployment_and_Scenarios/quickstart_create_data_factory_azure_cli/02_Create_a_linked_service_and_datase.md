---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_azure_cli/02_Create_a_linked_service_and_datase"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create an Azure Data Factory using Azure CLI - Create a linked service and datasets

[← Prepare a container and test file](<01_Prepare_a_container_and_test_file.md>) · [Create and run the pipeline →](<03_Create_and_run_the_pipeline.md>) · section 2/3 of [Quickstart: Create an Azure Data Factory using Azure CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - This quickstart creates an Azure Data Factory, including a linked service, datasets, and a pipeline. You can run the pipeline to do a file copy action.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Next, create a linked service and two datasets.

1. Get the connection string for your storage account by using the [az storage account show-connection-string](https://learn.microsoft.com/en-us/cli/azure/datafactory#az-datafactory-factory-show) command:

   ```azurecli
   az storage account show-connection-string --resource-group ADFQuickStartRG \
       --name adfquickstartstorage --key primary
   ```

1. In your working directory, create a JSON file with this content, which includes your own connection string from the previous step. Name the file `AzureStorageLinkedService.json`:

    ```json
    {
        "type": "AzureBlobStorage",
        "typeProperties": {
            "connectionString": "DefaultEndpointsProtocol=https;AccountName=<accountName>;AccountKey=<accountKey>;EndpointSuffix=core.windows.net"
        }
    }
    ```

1. Create a linked service, named `AzureStorageLinkedService`, by using the [az datafactory linked-service create](https://learn.microsoft.com/en-us/cli/azure/datafactory/linked-service#az-datafactory-linked-service-create) command:

   ```azurecli
   az datafactory linked-service create --resource-group ADFQuickStartRG \
       --factory-name ADFTutorialFactory --linked-service-name AzureStorageLinkedService \
       --properties AzureStorageLinkedService.json
   ```

1. In your working directory, create a JSON file with this content, named `InputDataset.json`:

    ```json
    {
        "linkedServiceName": {
            "referenceName": "AzureStorageLinkedService",
            "type": "LinkedServiceReference"
        },
        "annotations": [],
        "type": "Binary",
        "typeProperties": {
            "location": {
                "type": "AzureBlobStorageLocation",
                "fileName": "emp.txt",
                "folderPath": "input",
                "container": "adftutorial"
            }
        }
    }
    ```

1. Create an input dataset named `InputDataset` by using the [az datafactory dataset create](https://learn.microsoft.com/en-us/cli/azure/datafactory/dataset#az-datafactory-dataset-create) command:

   ```azurecli
   az datafactory dataset create --resource-group ADFQuickStartRG \
       --dataset-name InputDataset --factory-name ADFTutorialFactory \
       --properties InputDataset.json
   ```

1. In your working directory, create a JSON file with this content, named `OutputDataset.json`:

    ```json
    {
        "linkedServiceName": {
            "referenceName": "AzureStorageLinkedService",
            "type": "LinkedServiceReference"
        },
        "annotations": [],
        "type": "Binary",
        "typeProperties": {
            "location": {
                "type": "AzureBlobStorageLocation",
                "folderPath": "output",
                "container": "adftutorial"
            }
        }
    }
    ```

1. Create an output dataset named `OutputDataset` by using the [az datafactory dataset create](https://learn.microsoft.com/en-us/cli/azure/datafactory/dataset#az-datafactory-dataset-create) command:

   ```azurecli
   az datafactory dataset create --resource-group ADFQuickStartRG \
       --dataset-name OutputDataset --factory-name ADFTutorialFactory \
       --properties OutputDataset.json
   ```
