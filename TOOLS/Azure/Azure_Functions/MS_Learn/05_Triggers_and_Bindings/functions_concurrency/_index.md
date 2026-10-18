---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_concurrency"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Concurrency in Azure Functions

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency)

<!-- explainer:start -->
> **From Microsoft Learn** - Become familiar with concurrency behavior of event-driven triggers in Azure Functions. Find information about fixed per-instance and dynamic concurrency models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency](https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Functions, a single function app instance allows for multiple events to be processed concurrently. Because these run on the same compute instance, they share memory, CPU, and connection resources. In certain hosting plans, high demand on a specific instance causes the Functions host to automatically create new instances to handle the increased load. In these _dynamic scale_ plans, there's a tradeoff between concurrency and scaling behaviors. To provide more control over how your app runs, Functions provides a way for you to manage the number of concurrent executions.

Functions provides two main ways of managing concurrency:

- [Fixed per-instance concurrency](#fixed-per-instance-concurrency): You can configure host-level limits on concurrency that are specific to individual triggers. This model is the default concurrency behavior for Functions.
- [Dynamic concurrency](#dynamic-concurrency): For certain trigger types, the Functions host can automatically determine the best level of concurrency for that trigger in your function app. You must [opt in to this concurrency model](#dynamic-concurrency-configuration). 

This article describes the concurrency behaviors of event-driven triggers in Functions and how these behaviors affect scaling in dynamic plans. It also compares the fixed per-instance and dynamic concurrency models.

## Sections (read in order)

1. [Scaling versus concurrency](<01_Scaling_versus_concurrency.md>)
2. [Fixed per-instance concurrency](<02_Fixed_per_instance_concurrency.md>)
3. [HTTP trigger concurrency](<03_HTTP_trigger_concurrency.md>)
4. [Determine optimal fixed per-instance concurrency](<04_Determine_optimal_fixed_per_instan.md>)
5. [Dynamic concurrency](<05_Dynamic_concurrency.md>)
