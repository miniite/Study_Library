---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_compare_logic_apps_ms_flow_webjobs/03_Compare_Functions_and_WebJobs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Choose the right integration and automation services in Azure - Compare Functions and WebJobs

[← Compare Azure Functions and Azure Logic Apps](<02_Compare_Azure_Functions_and_Azure.md>) · [overview ↑](<_index.md>) · section 3/3 of [Choose the right integration and automation services in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Compare Microsoft cloud services that are optimized for integration tasks: Power Automate, Logic Apps, Functions, and WebJobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Like Azure Functions, Azure App Service WebJobs with the WebJobs SDK is a *code-first* integration service that is designed for developers. Both are built on [Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview) and support features such as [source control integration](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/deploy-continuous-deployment), [authentication](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization), and [monitoring with Application Insights integration](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>).

### WebJobs and the WebJobs SDK

You can use the *WebJobs* feature of App Service to run a script or code in the context of an App Service web app. The *WebJobs SDK* is a framework designed for WebJobs that simplifies the code you write to respond to events in Azure services. For example, you might respond to the creation of an image blob in Azure Storage by creating a thumbnail image. The WebJobs SDK runs as a .NET console application, which you can deploy to a WebJob. 

WebJobs and the WebJobs SDK work best together, but you can use WebJobs without the WebJobs SDK and vice versa. A WebJob can run any program or script that runs in the App Service sandbox. A WebJobs SDK console application can run anywhere console applications run, such as on-premises servers.

### Comparison table

Azure Functions is built on the WebJobs SDK, so it shares many of the same event triggers and connections to other Azure services. Here are some factors to consider when you're choosing between Azure Functions and WebJobs with the WebJobs SDK:

|  | Functions | WebJobs with WebJobs SDK |
| --- | --- | --- |
|**[Serverless app model](https://azure.microsoft.com/solutions/serverless/) with [automatic scaling](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>)**|✔||
|**[Develop and test in browser](<../functions_get_started.md>)** |✔||
|**[Pay-per-use pricing](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)**|✔||
|**[Integration with Logic Apps](<../../03_Tutorials/functions_twitter_email/_index.md>)**|✔||
| **Trigger events** |[Timer](<../../05_Triggers_and_Bindings/functions_bindings_timer/_index.md>)<br>[Azure Storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob/_index.md>)<br>[Azure Service Bus](<../../05_Triggers_and_Bindings/functions_bindings_service_bus/_index.md>)<br>[Azure Cosmos DB](<../../05_Triggers_and_Bindings/functions_bindings_cosmosdb/_index.md>)<br>[Azure Event Hubs](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs/_index.md>)<br>[HTTP/WebHook (GitHub, Slack)](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook.md>)<br>[Azure Event Grid](<../../05_Triggers_and_Bindings/functions_bindings_event_grid/_index.md>)|[Timer](<../../05_Triggers_and_Bindings/functions_bindings_timer/_index.md>)<br>[Azure Storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob/_index.md>)<br>[Azure Service Bus](<../../05_Triggers_and_Bindings/functions_bindings_service_bus/_index.md>)<br>[Azure Cosmos DB](<../../05_Triggers_and_Bindings/functions_bindings_cosmosdb/_index.md>)<br>[Azure Event Hubs](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs/_index.md>)<br>[File system](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/WebJobs.Extensions/Extensions/Files/FileTriggerAttribute.cs)|
| **Supported languages**  |C#<br>F#<br>JavaScript<br>Java<br>Python<br>PowerShell |C#<sup>1</sup>|
|**Package managers**|npm and NuGet|NuGet<sup>2</sup>|

<sup>1</sup> WebJobs (without the WebJobs SDK) supports languages such as C#, Java, JavaScript, Bash, .cmd, .bat, PowerShell, PHP, TypeScript, Python, and more. A WebJob can run any program or script that can run in the App Service sandbox.

<sup>2</sup> WebJobs (without the WebJobs SDK) supports npm and NuGet.

### Summary

Azure Functions offers more developer productivity than Azure App Service WebJobs does. Azure Functions also offers more options for programming languages, development environments, Azure service integration, and pricing. For most scenarios, it's the best choice.

Here are two scenarios for which WebJobs might be the best choice:

* You need more control over the code that listens for events, the `JobHost` object. Functions offers a limited number of ways to customize `JobHost` behavior in the [host.json](<../../11_Reference/functions_host_json/_index.md>) file. Sometimes you need to do things that you can't specify by using a string in a JSON file. For example, only the WebJobs SDK lets you configure a custom retry policy for Azure Storage.
* You have an App Service app for which you want to run code snippets, and you want to manage them together in the same Azure DevOps environment.

For other scenarios where you want to run code snippets for integrating Azure or external services, choose Azure Functions over WebJobs with the WebJobs SDK.

<a name="together"></a>

## Power Automate, Logic Apps, Functions, and WebJobs together

You don't have to choose just one of these services. They integrate with each other and with external services.

A Power Automate flow can call an Azure Logic Apps workflow. An Azure Logic Apps workflow can call a function in Azure Functions, and vice versa. For example, see [Create a function that integrates with Azure Logic Apps](<../../03_Tutorials/functions_twitter_email/_index.md>).

Between Power Automate, Azure Logic Apps, and Functions, the integration experience between these services continues to improve over time. You can build a component in one service and use that component in the other services.

For more information about integration services, see [Power Automate frequently asked questions](https://learn.microsoft.com/en-us/power-automate/frequently-asked-questions).

## Related content

* [Get started with Power Automate](https://learn.microsoft.com/en-us/power-automate/getting-started)
* [Create an example Consumption logic app workflow](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/quickstart-create-example-consumption-workflow)
* [Get started with Azure Functions](<../functions_get_started.md>)
