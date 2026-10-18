---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scenarios/04_Run_scheduled_tasks"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions scenarios - Run scheduled tasks

[← Build AI-enabled apps](<03_Build_AI_enabled_apps.md>) · [Build a scalable web API →](<05_Build_a_scalable_web_API.md>) · section 4/8 of [Azure Functions scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Identify common scenarios that use Azure Functions to provide serverless compute resources in an Azure cloud-based architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Functions enables you to run your code based on a [cron schedule](<../../05_Triggers_and_Bindings/functions_bindings_timer/05_Usage.md#usage>) that you define.

To learn more, see [Create a function in the Azure portal that runs on a schedule](<../../04_Languages_and_Development/functions_create_scheduled_function/_index.md>).

For example, you might analyze a financial services customer database for duplicate entries every 15 minutes to avoid multiple communications going out to the same customer.

![Diagram of a scheduled task where a function cleans a database every 15 minutes deduplicating entries based on business logic.](<../../_media/scheduled_task_04fc2d.png>)

For examples, see these code snippets:

```csharp
[FunctionName("TimerTriggerCSharp")]
public static void Run([TimerTrigger("0 */15 * * * *")]TimerInfo myTimer, ILogger log)
{
    if (myTimer.IsPastDue)
    {
        log.LogInformation("Timer is running late!");
    }
    log.LogInformation($"C# Timer trigger function executed at: {DateTime.Now}");

    // Perform the database deduplication
}
```
+ [Quickstart: Run scheduled tasks using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_scheduled_tasks/_index.md>)

Consider this example:

+ [Quickstart: Run scheduled tasks using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_scheduled_tasks/_index.md>)

Consider this example:

+ [Quickstart: Run scheduled tasks using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_scheduled_tasks/_index.md>)

Consider this example:

+ [Quickstart: Run scheduled tasks using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_scheduled_tasks/_index.md>)

Consider this example:

+ [Quickstart: Run scheduled tasks using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_scheduled_tasks/_index.md>)

Consider this example:

+ [Quickstart: Run scheduled tasks using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_scheduled_tasks/_index.md>)
