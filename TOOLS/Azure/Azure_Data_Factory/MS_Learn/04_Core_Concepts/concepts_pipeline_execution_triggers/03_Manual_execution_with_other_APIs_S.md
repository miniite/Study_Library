---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_pipeline_execution_triggers/03_Manual_execution_with_other_APIs_S"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline execution and triggers in Azure Data Factory or Azure Synapse Analytics - Manual execution with other APIs/SDKs

[← Manual execution](<02_Manual_execution.md>) · [Trigger Types →](<04_Trigger_Types.md>) · section 3/9 of [Pipeline execution and triggers in Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - This article provides information about how to execute a pipeline in Azure Data Factory or Azure Synapse Analytics, either on-demand or by creating a trigger.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipeline-execution-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can manually run your pipeline by using one of the following methods:

- .NET SDK
- Azure PowerShell module
- REST API
- Python SDK

### .NET SDK

The following sample call shows you how to run your pipeline by using the .NET SDK manually:

```csharp
client.Pipelines.CreateRunWithHttpMessagesAsync(resourceGroup, dataFactoryName, pipelineName, parameters)
```

For a complete sample, see [Quickstart: Create a data factory by using the .NET SDK](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>).

> **Note**
> You can use the .NET SDK to invoke pipelines from Azure Functions, from your web services, and so on.

### Azure PowerShell

The following sample command shows you how to manually run your pipeline by using Azure PowerShell:

```powershell
Invoke-AzDataFactoryV2Pipeline -DataFactory $df -PipelineName "Adfv2QuickStartPipeline" -ParameterFile .\PipelineParameters.json -ResourceGroupName "myResourceGroup"
```

You pass parameters in the body of the request payload. In the .NET SDK, Azure PowerShell, and the Python SDK, you pass values in a dictionary that's passed as an argument to the call:

```json
{
  "sourceBlobContainer": "MySourceFolder",
  "sinkBlobContainer": "MySinkFolder"
}
```

The response payload is a unique ID of the pipeline run:

```json
{
  "runId": "0448d45a-a0bd-23f3-90a5-bfeea9264aed"
}
```

For a complete sample, see [Quickstart: Create a data factory by using Azure PowerShell](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>).

### Python SDK

For a complete sample, see [Quickstart: Create a data factory and pipeline using Python](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_python/_index.md>)

### REST API

The following sample command shows you how to run your pipeline by using the REST API manually:

```
POST
https://management.azure.com/subscriptions/mySubId/resourceGroups/myResourceGroup/providers/Microsoft.DataFactory/factories/myDataFactory/pipelines/copyPipeline/createRun?api-version=2017-03-01-preview
```

For a complete sample, see [Quickstart: Create a data factory by using the REST API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_rest_api/_index.md>).
