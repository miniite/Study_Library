---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_azure_cli/03_Create_and_run_the_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create an Azure Data Factory using Azure CLI - Create and run the pipeline

[← Create a linked service and datasets](<02_Create_a_linked_service_and_datase.md>) · [overview ↑](<_index.md>) · section 3/3 of [Quickstart: Create an Azure Data Factory using Azure CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - This quickstart creates an Azure Data Factory, including a linked service, datasets, and a pipeline. You can run the pipeline to do a file copy action.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Finally, create and run the pipeline.

1. In your working directory, create a JSON file with this content named `Adfv2QuickStartPipeline.json`:

    ```json
    {
        "name": "Adfv2QuickStartPipeline",
        "properties": {
            "activities": [
                {
                    "name": "CopyFromBlobToBlob",
                    "type": "Copy",
                    "dependsOn": [],
                    "policy": {
                        "timeout": "7.00:00:00",
                        "retry": 0,
                        "retryIntervalInSeconds": 30,
                        "secureOutput": false,
                        "secureInput": false
                    },
                    "userProperties": [],
                    "typeProperties": {
                        "source": {
                            "type": "BinarySource",
                            "storeSettings": {
                                "type": "AzureBlobStorageReadSettings",
                                "recursive": true
                            }
                        },
                        "sink": {
                            "type": "BinarySink",
                            "storeSettings": {
                                "type": "AzureBlobStorageWriteSettings"
                            }
                        },
                        "enableStaging": false
                    },
                    "inputs": [
                        {
                            "referenceName": "InputDataset",
                            "type": "DatasetReference"
                        }
                    ],
                    "outputs": [
                        {
                            "referenceName": "OutputDataset",
                            "type": "DatasetReference"
                        }
                    ]
                }
            ],
            "annotations": []
        }
    }
    ```

1. Create a pipeline named `Adfv2QuickStartPipeline` by using the [az datafactory pipeline create](https://learn.microsoft.com/en-us/cli/azure/datafactory/pipeline#az-datafactory-pipeline-create) command:

   ```azurecli
   az datafactory pipeline create --resource-group ADFQuickStartRG \
       --factory-name ADFTutorialFactory --name Adfv2QuickStartPipeline \
       --pipeline Adfv2QuickStartPipeline.json
   ```

1. Run the pipeline by using the [az datafactory pipeline create-run](https://learn.microsoft.com/en-us/cli/azure/datafactory/pipeline#az-datafactory-pipeline-create-run) command:

   ```azurecli
   az datafactory pipeline create-run --resource-group ADFQuickStartRG \
       --name Adfv2QuickStartPipeline --factory-name ADFTutorialFactory
   ```

   This command returns a run ID. Copy it for use in the next command.

1. Verify that the pipeline run succeeded by using the [az datafactory pipeline-run show](https://learn.microsoft.com/en-us/cli/azure/datafactory/pipeline-run#az-datafactory-pipeline-run-show) command:

   ```azurecli
   az datafactory pipeline-run show --resource-group ADFQuickStartRG \
       --factory-name ADFTutorialFactory --run-id 00000000-0000-0000-0000-000000000000
   ```

You can also verify that your pipeline ran as expected by using the [Azure portal](https://portal.azure.com/). For more information, see [Review deployed resources](<../quickstart_create_data_factory_powershell/06_Create_a_pipeline_run.md#review-deployed-resources>).

## Clean up resources

All of the resources in this quickstart are part of the same resource group. To remove them all, use the [az group delete](https://learn.microsoft.com/en-us/cli/azure/group#az-group-delete) command:

```azurecli
az group delete --name ADFQuickStartRG
```

If you're using this resource group for anything else, instead, delete individual resources. For instance, to remove the linked service, use the [az datafactory linked-service delete](https://learn.microsoft.com/en-us/cli/azure/datafactory/linked-service#az-datafactory-linked-service-delete) command.

In this quickstart, you created the following JSON files:

- AzureStorageLinkedService.json
- InputDataset.json
- OutputDataset.json
- Adfv2QuickStartPipeline.json

Delete them by using standard Bash commands.

## Related content

- [Pipelines and activities in Azure Data Factory](<../../04_Core_Concepts/concepts_pipelines_activities/_index.md>)
- [Linked services in Azure Data Factory](<../../04_Core_Concepts/concepts_linked_services/_index.md>)
- [Datasets in Azure Data Factory](<../../04_Core_Concepts/concepts_datasets_linked_services/_index.md>)
- [Transform data in Azure Data Factory](<../../07_Mapping_Data_Flows_and_Transforms/transform_data/_index.md>)
