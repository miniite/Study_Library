---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/node_scale_performance"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize performance and scaling for Node.js Azure Functions

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to optimize Node.js Azure Functions for high throughput, efficient scaling, and low latency under load.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance](https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When developing for Azure Functions by using TypeScript and Node.js, you need to understand how your functions perform and how that performance affects the way your function app scales. This understanding is more important when designing highly performant apps. The main factors to consider when designing, writing, and configuring your function apps are horizontal scaling, throughput performance configurations, and Node.js-specific optimizations.

## Sections (read in order)

1. [Horizontal scaling](<01_Horizontal_scaling.md>)
2. [Improving throughput performance](<02_Improving_throughput_performance.md>)
3. [Monitoring and profiling](<03_Monitoring_and_profiling.md>)
