---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_concurrency/04_Determine_optimal_fixed_per_instan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Concurrency in Azure Functions - Determine optimal fixed per-instance concurrency

[← HTTP trigger concurrency](<03_HTTP_trigger_concurrency.md>) · [Dynamic concurrency →](<05_Dynamic_concurrency.md>) · section 4/5 of [Concurrency in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Become familiar with concurrency behavior of event-driven triggers in Azure Functions. Find information about fixed per-instance and dynamic concurrency models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency](https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Fixed per-instance concurrency configurations give you control of certain trigger behaviors, such as throttling your functions. But it can be difficult to determine the optimal values for these settings. Generally, you have to arrive at acceptable values by an iterative process of load testing. Even after you determine a set of values that work for a particular load profile, the number of events that arrive from your connected services can change from day to day. This variability can cause your app to run with suboptimal values. For example, your function app might process demanding message payloads on the last day of the week, which requires you to throttle concurrency down. However, during the rest of the week, the message payloads might be lighter, which means you can use a higher concurrency level the rest of the week. 

Ideally, the system should allow instances to process as much work as they can while keeping each instance healthy and latencies low. Dynamic concurrency is designed for that purpose.
