---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/control_flow_azure_function_activity/05_Timeout_and_long_running_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Function activity in Azure Data Factory - Timeout and long-running functions

[← Routing and queries](<04_Routing_and_queries.md>) · [overview ↑](<_index.md>) · section 5/5 of [Azure Function activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use the Azure Function activity to run an Azure Function in an Azure Data Factory or Azure Synapse Analytics pipeline
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-azure-function-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions times out after 230 seconds regardless of the `functionTimeout` setting you've configured in the settings. For more information, see [this article](https://learn.microsoft.com/en-us/azure/data-factory/../azure-functions/functions-scale#timeout). To work around this behavior, follow an async pattern or use Durable Functions. The benefit of Durable Functions is that they offer their own state-tracking mechanism, so you don't need to implement your own state-tracking.

Learn more about Durable Functions in [this article](https://learn.microsoft.com/en-us/azure/data-factory/../durable-task/durable-functions/durable-functions-overview). You can set up an Azure Function Activity to call the Durable Function, which will return a response with a different URI, such as [this example](https://learn.microsoft.com/en-us/azure/data-factory/../durable-task/durable-functions/durable-functions-http-features#http-api-url-discovery). Because `statusQueryGetUri` returns HTTP Status 202 while the function is running, you can poll the status of the function by using a Web Activity. Set up a Web Activity with the `url` field set to `@activity('<AzureFunctionActivityName>').output.statusQueryGetUri`. When the Durable Function completes, the output of the function is the output of the Web Activity.

## Sample

You can find a sample that uses an Azure Function to extract the content of a tar file [here](https://github.com/Azure/Azure-DataFactory/tree/master/SamplesV2/UntarAzureFilesWithAzureFunction).

## Related content

Learn more about supported activities in [Pipelines and activities](<../../04_Core_Concepts/concepts_pipelines_activities/_index.md>).
