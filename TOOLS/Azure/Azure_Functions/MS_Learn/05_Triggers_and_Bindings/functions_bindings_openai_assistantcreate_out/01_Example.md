---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_openai_assistantcreate_out/01_Example"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistantcreate-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure OpenAI assistant create output binding for Azure Functions - Example

[← overview](<_index.md>) · [Connections →](<02_Connections.md>) · section 1/2 of [Azure OpenAI assistant create output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to use the Azure OpenAI assistant create output binding to create Azure OpenAI assistants from your function code executions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistantcreate-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistantcreate-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Go support isn't currently available for this binding.

This example demonstrates the creation process, where the HTTP PUT function that creates a new assistant chat bot with the specified ID. The response to the prompt is returned in the HTTP response.  

This example demonstrates the creation process, where the HTTP PUT function that creates a new assistant chat bot with the specified ID. The response to the prompt is returned in the HTTP response.  

This example demonstrates the creation process, where the HTTP PUT function that creates a new assistant chat bot with the specified ID. The response to the prompt is returned in the HTTP response.  

This example demonstrates the creation process, where the HTTP PUT function that creates a new assistant chat bot with the specified ID. The response to the prompt is returned in the HTTP response.  

Here's the _function.json_ file for Create Assistant:

For more information about *function.json* file properties, see the [Configuration](#configuration) section.

{{This comes from the example code comment}} 

This example demonstrates the creation process, where the HTTP PUT function that creates a new assistant chat bot with the specified ID. The response to the prompt is returned in the HTTP response.

## Attributes

Apply the `CreateAssistant` attribute to define an assistant create output binding, which supports these parameters:

| Parameter | Description |
| --------- | ----------- |
| **Id** | The identifier of the assistant to create. |
| **Instructions** | _Optional_. The instructions that are provided to assistant to follow. |
| **ChatStorageConnectionSetting** | _Optional_. The configuration section name for the table settings for chat storage. The default value is `AzureWebJobsStorage`. |
| **CollectionName** | _Optional_. The table collection name for chat storage. The default value is `ChatState`. |

## Annotations

The `CreateAssistant` annotation enables you to define an assistant create output binding, which supports these parameters: 

| Element | Description |
| ------- | ----------- |
| **name** | Gets or sets the name of the output binding. |
| **id** | The identifier of the assistant to create. |
| **instructions** | _Optional_. The instructions that are provided to assistant to follow. |
| **chatStorageConnectionSetting** | _Optional_. The configuration section name for the table settings for chat storage. The default value is `AzureWebJobsStorage`. |
| **collectionName** | _Optional_. The table collection name for chat storage. The default value is `ChatState`. |

## Decorators

During the preview, define the output binding as a `generic_output_binding` binding of type `createAssistant`, which supports these parameters:

|Parameter | Description |
|---------|-------------|
| **arg_name** | The name of the variable that represents the binding parameter. |
| **id** | The identifier of the assistant to create. |
| **instructions** | _Optional_. The instructions that are provided to assistant to follow. |
| **chat_storage_connection_setting** | _Optional_. The configuration section name for the table settings for chat storage. The default value is `AzureWebJobsStorage`. |
| **collection_name** | _Optional_. The table collection name for chat storage. The default value is `ChatState`. |

## Configuration

The binding supports these configuration properties that you set in the function.json file.

|Property | Description |
|-----------------------|-------------|
| **type** | Must be `CreateAssistant`. |
| **direction** | Must be `out`. |
| **name** | The name of the output binding. |
| **id** | The identifier of the assistant to create. |
| **instructions** | _Optional_. The instructions that are provided to assistant to follow. |
| **chatStorageConnectionSetting** | _Optional_. The configuration section name for the table settings for chat storage. The default value is `AzureWebJobsStorage`. |
| **collectionName** | _Optional_. The table collection name for chat storage. The default value is `ChatState`. |

## Configuration

The binding supports these properties, which are defined in your code: 

|Property | Description |
|-----------------------|-------------|
| **id** | The identifier of the assistant to create. |
| **instructions** | _Optional_. The instructions that are provided to assistant to follow. |
| **chatStorageConnectionSetting** | _Optional_. The configuration section name for the table settings for chat storage. The default value is `AzureWebJobsStorage`. |
| **collectionName** | _Optional_. The table collection name for chat storage. The default value is `ChatState`. |

## Usage

See the [Example section](#example) for complete examples.
