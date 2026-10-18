---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_rabbitmq"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RabbitMQ bindings for Azure Functions overview

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to send Azure RabbitMQ triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions integrates with [RabbitMQ](https://www.rabbitmq.com/) via [triggers and bindings](<functions_triggers_bindings/_index.md>). 

> **Note**
> The RabbitMQ bindings are only fully supported on [Elastic Premium](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-premium-plan) and [Dedicated (App Service)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dedicated-plan) plans. [Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan) and [Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/consumption-plan) plans aren't yet supported.
>
> RabbitMQ bindings aren't supported by the Azure Functions v1.x runtime.

The Azure Functions RabbitMQ extension allows you to send and receive messages using the RabbitMQ API with Functions.

| Action | Type |
|---------|---------|
| Run a function when a RabbitMQ message comes through the queue | [Trigger](<functions_bindings_rabbitmq_trigger/_index.md>) |
| Send RabbitMQ messages |[Output binding](<functions_bindings_rabbitmq_output/_index.md>) |

## Prerequisites

Before working with the RabbitMQ extension, you must [set up your RabbitMQ endpoint](https://github.com/Azure/azure-functions-rabbitmq-extension/wiki/Setting-up-a-RabbitMQ-Endpoint). To learn more about RabbitMQ, see the [getting started page](https://www.rabbitmq.com/getstarted.html).

## Install extension

The extension NuGet package you install depends on the C# mode you're using in your function app: 

**Isolated worker model**

Functions execute in an isolated C# worker process. To learn more, see [Guide for running C# Azure Functions in an isolated worker process](<../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>).

Add the extension to your project by installing this [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Rabbitmq).

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

Functions execute in the same process as the Functions host. To learn more, see [Develop C# class library functions using Azure Functions](<../04_Languages_and_Development/functions_dotnet_class_library/_index.md>).

Add the extension to your project by installing this [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.RabbitMQ).

---

## Install bundle

To be able to use this binding extension in your app, make sure that the *host.json* file in the root of your project contains this `extensionBundle` reference:

```json
{
    "version": "2.0",
    "extensionBundle": {
        "id": "Microsoft.Azure.Functions.ExtensionBundle",
        "version": "[4.0.0, 5.0.0)"
    }
}
```

In this example, the `version` value of `[4.0.0, 5.0.0)` instructs the Functions host to use a bundle version that is at least `4.0.0` but less than `5.0.0`, which includes all potential versions of 4.x. This notation effectively maintains your app on the latest available minor version of the v4.x extension bundle.

When possible, you should use the latest extension bundle major version and allow the runtime to automatically maintain the latest minor version. You can view the contents of the latest bundle on the [extension bundles release page](https://github.com/Azure/azure-functions-extension-bundles/releases/latest). For more information, see [Azure Functions extension bundles](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/extension-bundles).
## host.json settings

This section describes the configuration settings available for this binding in version 2.x and later. Settings in the host.json file apply to all functions in a function app instance. For more information about function app configuration settings, see [host.json reference for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-host-json).

```json
{
    "version": "2.0",
    "extensions": {
        "rabbitMQ": {
            "prefetchCount": 100,
            "queueName": "queue",
            "connectionString": "%<MyConnectionAppSetting>%",
            "port": 10
        }
    }
}
```

|Property  |Default | Description |
|---------|---------|---------|
|`prefetchCount`|30|Gets or sets the number of messages that the message receiver can simultaneously request and is cached.|
|`queueName`|n/a| Name of the queue to receive messages from.|
|`connectionString`|n/a|The app setting that contains the RabbitMQ message queue connection string. |
|`port`|0|(ignored if using connectionString) Gets or sets the Port used. Defaults to 0, which points to rabbitmq client's default port setting: 5672.|

## Related articles

- [Run a function when a RabbitMQ message is created (Trigger)](<functions_bindings_rabbitmq_trigger/_index.md>)
- [Send RabbitMQ messages from Azure Functions (Output binding)](<functions_bindings_rabbitmq_output/_index.md>)
