---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_azure_cli/01_Prepare_a_container_and_test_file"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create an Azure Data Factory using Azure CLI - Prepare a container and test file

[← overview](<_index.md>) · [Create a linked service and datasets →](<02_Create_a_linked_service_and_datase.md>) · section 1/3 of [Quickstart: Create an Azure Data Factory using Azure CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - This quickstart creates an Azure Data Factory, including a linked service, datasets, and a pipeline. You can run the pipeline to do a file copy action.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This quickstart uses an Azure Storage account, which includes a container with a file.

1. To create a resource group named `ADFQuickStartRG`, use the [az group create](https://learn.microsoft.com/en-us/cli/azure/group#az-group-create) command:

   ```azurecli
   az group create --name ADFQuickStartRG --location eastus
   ```

1. Create a storage account by using the [az storage account create](https://learn.microsoft.com/en-us/cli/azure/storage/container#az-storage-container-create) command:

   ```azurecli
   az storage account create --resource-group ADFQuickStartRG \
       --name adfquickstartstorage --location eastus
   ```

1. Create a container named `adftutorial` by using the [az storage container create](https://learn.microsoft.com/en-us/cli/azure/storage/container#az-storage-container-create) command:

   ```azurecli
   az storage container create --resource-group ADFQuickStartRG --name adftutorial \
       --account-name adfquickstartstorage --auth-mode key
   ```

1. In the local directory, create a file named `emp.txt` to upload. If you're working in Azure Cloud Shell, you can find the current working directory by using the `echo $PWD` Bash command. You can use standard Bash commands, like `cat`, to create a file:

   ```console
   cat > emp.txt
   This is text.
   ```

   Use **Ctrl+D** to save your new file.

1. To upload the new file to your Azure storage container, use the [az storage blob upload](https://learn.microsoft.com/en-us/cli/azure/storage/blob#az-storage-blob-upload) command:

   ```azurecli
   az storage blob upload --account-name adfquickstartstorage --name input/emp.txt \
       --container-name adftutorial --file emp.txt --auth-mode key
   ```

   This command uploads to a new folder named `input`.

## Create a data factory

To create an Azure data factory, run the [az datafactory create](https://learn.microsoft.com/en-us/cli/azure/datafactory#az-datafactory-create) command:

```azurecli
az datafactory create --resource-group ADFQuickStartRG \
    --factory-name ADFTutorialFactory
```

> **Important**
> Replace `ADFTutorialFactory` with a globally unique data factory name, for example, ADFTutorialFactorySP1127.

You can see the data factory that you created by using the [az datafactory show](https://learn.microsoft.com/en-us/cli/azure/datafactory#az-datafactory-factory-show) command:

```azurecli
az datafactory show --resource-group ADFQuickStartRG \
    --factory-name ADFTutorialFactory
```
