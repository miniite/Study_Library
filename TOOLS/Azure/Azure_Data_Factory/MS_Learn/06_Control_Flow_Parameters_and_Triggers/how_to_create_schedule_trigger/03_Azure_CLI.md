---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_create_schedule_trigger/03_Azure_CLI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-schedule-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a trigger that runs a pipeline on a schedule - Azure CLI

[← Azure PowerShell](<02_Azure_PowerShell.md>) · [.NET SDK →](<04_NET_SDK.md>) · section 3/7 of [Create a trigger that runs a pipeline on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to create a trigger in Azure Data Factory or Azure Synapse Analytics that runs a pipeline on a schedule.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-schedule-trigger](https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-schedule-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section shows you how to use the Azure CLI to create, start, and monitor a schedule trigger. To see this sample working, first go through [Quickstart: Create an Azure Data Factory by using the Azure CLI](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_azure_cli/_index.md>). Then, follow the steps to create and start a schedule trigger that runs every 15 minutes. The trigger is associated with a pipeline named `Adfv2QuickStartPipeline` that you create as part of the quickstart.

### Prerequisites

### Sample code

1. In your working directory, create a JSON file named *MyTrigger.json* with the trigger's properties. For this example, use the following content:

    > **Important**
    > Before you save the JSON file, set the value of the `startTime` element to the current UTC time. Set the value of the `endTime` element to one hour past the current UTC time.

    ```json
    {
        "name": "MyTrigger",
        "type": "ScheduleTrigger",
        "typeProperties": {
            "recurrence": {
                "frequency": "Minute",
                "interval": 15,
                "startTime": "2017-12-08T00:00:00Z",
                "endTime": "2017-12-08T01:00:00Z",
                "timeZone": "UTC"
            }
        },
        "pipelines": [{
                "pipelineReference": {
                    "type": "PipelineReference",
                    "referenceName": "Adfv2QuickStartPipeline"
                },
                "parameters": {
                    "inputPath": "adftutorial/input",
                    "outputPath": "adftutorial/output"
                }
            }
        ]
    }
    ```

    In the JSON snippet:

    - The `type` element of the trigger is set to `ScheduleTrigger`.
    - The `frequency` element is set to `Minute` and the `interval` element is set to `15`. As such, the trigger runs the pipeline every 15 minutes between the start and end times.
    - The `timeZone` element specifies the time zone in which the trigger is created. This setting affects both `startTime` and `endTime`.
    - The `endTime` element is one hour after the value of the `startTime` element. As such, the trigger runs the pipeline 15 minutes, 30 minutes, and 45 minutes after the start time. Don't forget to update the start time to the current UTC time and the end time to one hour past the start time.

        > **Important**
        > For the UTC time zone, the `startTime` and endTime need to follow the format `yyyy-MM-ddTHH:mm:ss`**Z**. For other time zones, `startTime` and `endTime` follow the `yyyy-MM-ddTHH:mm:ss` format.
        >
        > Per the ISO 8601 standard, the _Z_ suffix is used to timestamp mark the datetime to the UTC time zone and render the `timeZone` field useless. If the _Z_ suffix is missing for the UTC time zone, the result is an error upon trigger _activation_.

    - The trigger is associated with the `Adfv2QuickStartPipeline` pipeline. To associate multiple pipelines with a trigger, add more `pipelineReference` sections.
    - The pipeline in the quickstart takes two `parameters` values: `inputPath` and `outputPath`. You pass values for these parameters from the trigger.

1. Create a trigger by using the [az datafactory trigger create](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger#az-datafactory-trigger-create) command:

    ```azurecli
    az datafactory trigger create --resource-group "ADFQuickStartRG" --factory-name "ADFTutorialFactory"  --name "MyTrigger" --properties @MyTrigger.json  
    ```

1. Confirm that the status of the trigger is **Stopped** by using the [az datafactory trigger show](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger#az-datafactory-trigger-show) command:

    ```azurecli
    az datafactory trigger show --resource-group "ADFQuickStartRG" --factory-name "ADFTutorialFactory" --name "MyTrigger" 
    ```

1. Start the trigger by using the [az datafactory trigger start](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger#az-datafactory-trigger-start) command:

    ```azurecli
    az datafactory trigger start --resource-group "ADFQuickStartRG" --factory-name "ADFTutorialFactory" --name "MyTrigger" 
    ```

1. Confirm that the status of the trigger is **Started** by using the [az datafactory trigger show](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger#az-datafactory-trigger-show) command:

    ```azurecli
    az datafactory trigger show --resource-group "ADFQuickStartRG" --factory-name "ADFTutorialFactory" --name "MyTrigger" 
    ```

1. Get the trigger runs in the Azure CLI by using the [az datafactory trigger-run query-by-factory](https://learn.microsoft.com/en-us/cli/azure/datafactory/trigger-run#az-datafactory-trigger-run-query-by-factory) command. To get information about the trigger runs, execute the following command periodically. Update the `last-updated-after` and `last-updated-before` values to match the values in your trigger definition:

    ```azurecli
    az datafactory trigger-run query-by-factory --resource-group "ADFQuickStartRG" --factory-name "ADFTutorialFactory" --filters operand="TriggerName" operator="Equals" values="MyTrigger" --last-updated-after "2017-12-08T00:00:00" --last-updated-before "2017-12-08T01:00:00"
    ```

    > **Note**
    > The trigger times of schedule triggers are specified in the UTC timestamp. _last-updated-after_ and _last-updated-before_ also expects the UTC timestamp.

    To monitor the trigger runs and pipeline runs in the Azure portal, see [Monitor pipeline runs](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/03_Review_deployed_resources.md#monitor-the-pipeline>).
