---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_consumption_costs/02_Behaviors_affecting_execution_time"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Estimating consumption-based costs - Behaviors affecting execution time

[← Consumption-based costs](<01_Consumption_based_costs.md>) · [Viewing and estimating costs from metrics →](<03_Viewing_and_estimating_costs_from.md>) · section 2/4 of [Estimating consumption-based costs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to better estimate the costs that you might incur when running your function app in either the Consumption plan or the Flex Consumption plan in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following behaviors of your functions can affect the execution time:

+ **Triggers and bindings**: The time taken to read input from and write output to your [function bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>) counts as execution time. For example, when your function uses an output binding to write a message to an Azure storage queue, your execution time includes the time taken to write the message to the queue, which is included in the calculation of the function cost. 

+ **Asynchronous execution**: The time that your function waits for the results of an async request (`await` in C#) counts as execution time. The GB-second calculation is based on the start and end time of the function and the memory usage over that period. What happens over that time in terms of CPU activity isn't factored into the calculation. You might be able to reduce costs during asynchronous operations by using [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/what-is-durable-task). You're not billed for time spent at awaits in orchestrator functions.
