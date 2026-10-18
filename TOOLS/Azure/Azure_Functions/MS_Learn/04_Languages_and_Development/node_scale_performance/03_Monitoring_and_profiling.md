---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/node_scale_performance/03_Monitoring_and_profiling"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize performance and scaling for Node.js Azure Functions - Monitoring and profiling

[← Improving throughput performance](<02_Improving_throughput_performance.md>) · [overview ↑](<_index.md>) · section 3/3 of [Optimize performance and scaling for Node.js Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to optimize Node.js Azure Functions for high throughput, efficient scaling, and low latency under load.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance](https://learn.microsoft.com/en-us/azure/azure-functions/node-scale-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `context.log()` to track execution timing within your function handler. For custom metrics and dependency tracking, use the [Application Insights Node.js SDK](https://github.com/microsoft/applicationinsights-node.js) directly. For more information, see [Track custom data](<../functions_reference_node/08_Track_custom_data.md#track-custom-data>).

The following example logs execution duration and memory usage:

```typescript
import { app, HttpRequest, HttpResponseInit, InvocationContext } from '@azure/functions';

async function trackedFunction(request: HttpRequest, context: InvocationContext): Promise<HttpResponseInit> {
    const startTime = Date.now();
    const memoryBefore = process.memoryUsage().heapUsed;

    try {
        const result = await processData(request);

        const duration = Date.now() - startTime;
        const memoryDelta = (process.memoryUsage().heapUsed - memoryBefore) / 1024 / 1024;

        context.log(`Execution time: ${duration}ms, Memory delta: ${memoryDelta.toFixed(2)}MB`);

        return { jsonBody: result };
    } catch (error) {
        context.error(`Function failed after ${Date.now() - startTime}ms`, error);
        throw error;
    }
}

app.http('trackedFunction', {
    methods: ['GET', 'POST'],
    handler: trackedFunction
});
```

By following these recommendations, you can significantly improve the performance and scalability of your Node.js Azure Functions applications.

## Related articles

- [Azure Functions developer reference guide for Node.js apps](<../functions_reference_node/_index.md>)
- [TypeScript build options](<../typescript_build_options/_index.md>)
- [Event-driven scaling in Azure Functions](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>)
- [Monitor Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>)
