---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_create_tumbling_window_trigger/02_Sample_for_Azure_PowerShell_and_th"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-tumbling-window-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a trigger that runs a pipeline on a tumbling window - Sample for Azure PowerShell and the Azure CLI

[← Azure Data Factory and Azure Synapse portal experience + Tumbling window trigger type properties](<01_Azure_Data_Factory_and_Azure_Synap.md>) · [overview ↑](<_index.md>) · section 2/2 of [Create a trigger that runs a pipeline on a tumbling window](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to create a trigger in Azure Data Factory or Azure Synapse Analytics that runs a pipeline on a tumbling window.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-tumbling-window-trigger](https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-tumbling-window-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Azure PowerShell**

This section shows you how to use Azure PowerShell to create, start, and monitor a trigger.

### Prerequisites

- **Azure subscription**: If you don't have an Azure subscription, [create a free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
- **Azure PowerShell**: Follow the instructions in [Install Azure PowerShell on Windows with PowerShellGet](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell).
- **Azure Data Factory**: Follow the instructions in [Create an Azure Data Factory by using PowerShell](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>) to create a data factory and a pipeline.

### Sample code

1. Create a JSON file named **MyTrigger.json** in the C:\ADFv2QuickStartPSH\ folder with the following content:

    > **Important**
    > Before you save the JSON file, set the value of the `startTime` element to the current Coordinated Universal Time (UTC) time. Set the value of the `endTime` element to one hour past the current UTC time.

    ```json
    {
      "name": "PerfTWTrigger",
      "properties": {
        "type": "TumblingWindowTrigger",
        "typeProperties": {
          "frequency": "Minute",
          "interval": "15",
          "startTime": "2017-09-08T05:30:00Z",
          "endTime" : "2017-09-08T06:30:00Z",
          "delay": "00:00:01",
          "retryPolicy": {
            "count": 2,
            "intervalInSeconds": 30
          },
          "maxConcurrency": 50
        },
        "pipeline": {
          "pipelineReference": {
            "type": "PipelineReference",
            "referenceName": "DynamicsToBlobPerfPipeline"
          },
          "parameters": {
            "windowStart": "@trigger().outputs.windowStartTime",
            "windowEnd": "@trigger().outputs.windowEndTime"
          }
        },
        "runtimeState": "Started"
      }
    }
    ```

1. Create a trigger by using the [Set-AzDataFactoryV2Trigger](https://learn.microsoft.com/en-us/powershell/module/az.datafactory/set-azdatafactoryv2trigger) cmdlet:

    ```powershell
    Set-AzDataFactoryV2Trigger -ResourceGroupName $ResourceGroupName -DataFactoryName $DataFactoryName -Name "MyTrigger" -DefinitionFile "C:\ADFv2QuickStartPSH\MyTrigger.json"
    ```

1. Confirm that the status of the trigger is **Stopped** by using the [Get-AzDataFactoryV2Trigger](https://learn.microsoft.com/en-us/powershell/module/az.datafactory/get-azdatafactoryv2trigger) cmdlet:

    ```powershell
    Get-AzDataFactoryV2Trigger -ResourceGroupName $ResourceGroupName -DataFactoryName $DataFactoryName -Name "MyTrigger"
    ```

1. Start the trigger by using the [Start-AzDataFactoryV2Trigger](https://learn.microsoft.com/en-us/powershell/module/az.datafactory/start-azdatafactoryv2trigger) cmdlet:

    ```powershell
    Start-AzDataFactoryV2Trigger -ResourceGroupName $ResourceGroupName -DataFactoryName $DataFactoryName -Name "MyTrigger"
    ```

1. Confirm that the status of the trigger is **Started** by using the [Get-AzDataFactoryV2Trigger](https://learn.microsoft.com/en-us/powershell/module/az.datafactory/get-azdatafactoryv2trigger) cmdlet:

    ```powershell
    Get-AzDataFactoryV2Trigger -ResourceGroupName $ResourceGroupName -DataFactoryName $DataFactoryName -Name "MyTrigger"
    ```

1. Get the trigger runs in Azure PowerShell by using the [Get-AzDataFactoryV2TriggerRun](https://learn.microsoft.com/en-us/powershell/module/az.datafactory/get-azdatafactoryv2triggerrun) cmdlet. To get information about the trigger runs, execute the following command periodically. Update the `TriggerRunStartedAfter` and `TriggerRunStartedBefore` values to match the values in your trigger definition:

    ```powershell
    Get-AzDataFactoryV2TriggerRun -ResourceGroupName $ResourceGroupName -DataFactoryName $DataFactoryName -TriggerName "MyTrigger" -TriggerRunStartedAfter "2017-12-08T00:00:00" -TriggerRunStartedBefore "2017-12-08T01:00:00"
    ```

**Azure CLI**

This section shows you how to use the Azure CLI to create, start, and monitor a trigger.

### Prerequisites

- Follow the instructions in [Create an Azure Data Factory by using the Azure CLI](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_azure_cli/_index.md>) to create a data factory and a pipeline.

### Sample code

1. In your working directory, create a JSON file named **MyTrigger.json** with the trigger's properties. For this sample, use the following content:

    > **Important**
    > Before you save the JSON file, set the value of `referenceName` to your pipeline name. Set the value of the `startTime` element to the current UTC time. Set the value of the `endTime` element to one hour past the current UTC time.

    ```json
    {
        "type": "TumblingWindowTrigger",
        "typeProperties": {
          "frequency": "Minute",
          "interval": "15",
          "startTime": "2017-12-08T00:00:00Z",
          "endTime": "2017-12-08T01:00:00Z",
          "delay": "00:00:01",
          "retryPolicy": {
            "count": 2,
            "intervalInSeconds": 30
          },
          "maxConcurrency": 50
        },
        "pipeline": {
          "pipelineReference": {
            "type": "PipelineReference",
            "referenceName": "DynamicsToBlobPerfPipeline"
          },
          "parameters": {
            "windowStart": "@trigger().outputs.windowStartTime",
            "windowEnd": "@trigger().outputs.windowEndTime"
          }
        },
        "runtimeState": "Started"
    }
    ```

1. Create a trigger by using the [az datafactory trigger create](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger#az-datafactory-trigger-create) command:

    > **Important**
    > For this step and all subsequent steps, replace `ResourceGroupName` with your resource group name. Replace `DataFactoryName` with your data factory's name.

    ```azurecli
    az datafactory trigger create --resource-group "ResourceGroupName" --factory-name "DataFactoryName"  --name "MyTrigger" --properties @MyTrigger.json  
    ```

1. Confirm that the status of the trigger is **Stopped** by using the [az datafactory trigger show](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger#az-datafactory-trigger-show) command:

    ```azurecli
    az datafactory trigger show --resource-group "ResourceGroupName" --factory-name "DataFactoryName" --name "MyTrigger" 
    ```

1. Start the trigger by using the [az datafactory trigger start](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger#az-datafactory-trigger-start) command:

    ```azurecli
    az datafactory trigger start --resource-group "ResourceGroupName" --factory-name "DataFactoryName" --name "MyTrigger" 
    ```

1. Confirm that the status of the trigger is **Started** by using the [az datafactory trigger show](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger#az-datafactory-trigger-show) command:

    ```azurecli
    az datafactory trigger show --resource-group "ResourceGroupName" --factory-name "DataFactoryName" --name "MyTrigger" 
    ```

1. Get the trigger runs in the Azure CLI by using the [az datafactory trigger-run query-by-factory](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger-run#az-datafactory-trigger-run-query-by-factory) command. To get information about the trigger runs, execute the following command periodically. Update the `last-updated-after` and `last-updated-before` values to match the values in your trigger definition:

    ```azurecli
    az datafactory trigger-run query-by-factory --resource-group "ResourceGroupName" --factory-name "DataFactoryName" --filters operand="TriggerName" operator="Equals" values="MyTrigger" --last-updated-after "2017-12-08T00:00:00Z" --last-updated-before "2017-12-08T01:00:00Z"
    ```
---

To monitor trigger runs and pipeline runs in the Azure portal, see [Monitor pipeline runs](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/03_Review_deployed_resources.md#monitor-the-pipeline>).

## Related content

* [Pipeline execution and triggers](<../../04_Core_Concepts/concepts_pipeline_execution_triggers/04_Trigger_Types.md#trigger-types>)
* [Create a tumbling window trigger dependency](<../tumbling_window_trigger_dependency/_index.md>)
* [Reference trigger metadata in pipeline runs](<../how_to_use_trigger_parameterization.md>)
