---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/node_scale_performance/01_Horizontal_scaling"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize performance and scaling for Node.js Azure Functions - Horizontal scaling

[← overview](<_index.md>) · [Improving throughput performance →](<02_Improving_throughput_performance.md>) · section 1/3 of [Optimize performance and scaling for Node.js Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to optimize Node.js Azure Functions for high throughput, efficient scaling, and low latency under load.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance](https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, Azure Functions automatically monitors the load on your application and creates more host instances for Node.js as needed. Azure Functions uses built-in thresholds for different trigger types to decide when to add instances, such as the age of messages and queue size for `QueueTrigger`. You can't configure these thresholds. For more information, see [Event-driven scaling in Azure Functions](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>).

To improve the scaling of your Node.js function app, follow this approach in order:

1. Start with default settings and optimize your code first by using async I/O patterns.
1. Scale out (add more instances) before you scale up the worker process count.
1. Increase `FUNCTIONS_WORKER_PROCESS_COUNT` only after load testing shows CPU saturation on each instance.
1. For I/O-bound workloads, keep the worker count conservative and focus on reducing blocking calls and dependency latency.
1. Re-test after each change and monitor throughput, latency, and error rates to validate improvements.
