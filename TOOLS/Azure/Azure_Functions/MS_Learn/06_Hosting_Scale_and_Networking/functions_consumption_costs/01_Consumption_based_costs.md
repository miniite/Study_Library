---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_consumption_costs/01_Consumption_based_costs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Estimating consumption-based costs - Consumption-based costs

[← overview](<_index.md>) · [Behaviors affecting execution time →](<02_Behaviors_affecting_execution_time.md>) · section 1/4 of [Estimating consumption-based costs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to better estimate the costs that you might incur when running your function app in either the Consumption plan or the Flex Consumption plan in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The way that consumption-based costs are calculated, including free grants, depends on the specific plan. For the most current cost and grant information, see the [Azure Functions pricing page](https://azure.microsoft.com/pricing/details/functions/).

**Flex Consumption plan**

There are two modes by which your costs are determined when running your apps in the Flex Consumption plan. Each mode is determined on a per-instance basis.

| Billing mode | Description |
| ---- | ---- |
| **On Demand** | When running in _on demand_ mode, you are billed only for the amount of time your function code is executing on your available instances. In on demand mode, no minimum instance count is required. You're billed for:<br/><br/>• The total amount of memory provisioned while each on demand instance is _actively_ executing functions (in GB-seconds), minus a free grant of GB-s per month.<br/>• The total number of executions, minus a free grant (number) of executions per month. |
| **Always ready** | You can configure one or more instances, assigned to specific trigger types (HTTP/Durable/Blob) and individual functions, that are always available to handle requests. When you have any always ready instances enabled, you're billed for:<br/><br/>• The total amount of memory provisioned across all of your always ready instances, known as the _baseline_ (in GB-seconds).<br/>• The total amount of memory provisioned during the time each always ready instance is _actively_ executing functions (in GB-seconds).<br/>• The total number of executions.<br/><br/>In always ready billing, there are no free grants. |

For the most up-to-date information on execution pricing, always ready baseline costs, and free grants for on demand executions, see the [Azure Functions pricing page](https://azure.microsoft.com/pricing/details/functions/#pricing).

This diagram shows how on-demand costs are determined in this plan: 

![Graph of Flex Consumption plan on-demand costs based on both load (instance count) and time.](<../../_media/billing_graph_828894.png>)

In addition to execution time, when you use one or more always ready instances, you pay a lower, baseline rate for the number of always ready instances you maintain. Execution time for always ready instances might be cheaper than execution time on instances with on demand execution.   

> **Important**
> This article uses on-demand pricing to help you understand example calculations. Always check the current costs on the [Azure Functions pricing page](https://azure.microsoft.com/pricing/details/functions/) when estimating costs you might incur while running your functions in the Flex Consumption plan. 

Consider a function app that has only HTTP triggers with these basic facts:

+ HTTP triggers handle 40 constant requests per second.
+ HTTP triggers handle 10 concurrent requests.
+ The instance memory size is 2,048 MB. 
+ You configure _no always ready instances_, which means the app can scale to zero.

In a situation like this, pricing depends more on the kind of work done during code execution. Let's look at two workload scenarios:

+ **CPU-bound workload:** In a CPU-bound workload, there's no advantage to processing multiple requests in parallel in the same instance. This limitation means that you're better off distributing each request to its own instance so requests complete as quickly as possible without contention. In this scenario, set a low [HTTP trigger concurrency](<../../05_Triggers_and_Bindings/functions_concurrency/03_HTTP_trigger_concurrency.md#http-trigger-concurrency>) of `1`. With 10 concurrent requests, the app scales to a steady state of roughly 10 instances, and each instance is continuously active processing one request at a time. 

    Because the size of each instance is ~2 GB, the consumption for a single continuously active instance is `2 GB * 3600 s = 7200 GB-s`. Assuming an on-demand execution rate of $0.000026 GB-s (without any free grants applied), the cost becomes `$0.1872 USD` per hour per instance. Because the CPU-bound app scales to 10 instances, the total hourly rate for execution time is `$1.872 USD`.

    Similarly, the on-demand per-execution charge (without any free grants) of 40 requests per second is equal to `40 * 3600 = 144,000` or `0.144 million` executions per hour. Assuming an on-demand rate of `$0.40` per million executions, the total (grant-free) hourly cost of executions is `0.144 * $0.40`, which is `$0.0576` per hour.
    
    In this scenario, the total hourly cost of running on-demand on 10 instances is `$1.872 + $0.0576s = $1.9296 USD`.

+ **IO bound workload:** In an IO-bound workload, most of the application time is spent waiting on incoming request, which might be limited by network throughput or other upstream factors. Because of the limited inputs, the code can process multiple operations concurrently without negative impacts. In this scenario, assume you can process all 10 concurrent requests on the same instance. 

    Because consumption charges are based only on the memory of each active instance, the consumption charge calculation is simply `2 GB * 3600 s = 7200 GB-s`, which at the assumed on-demand execution rate (without any free grants applied) is `$0.1872 USD` per hour for the single instance.

    As in the CPU-bound scenario, the on-demand per-execution charge (without any free grants) of 40 requests per second is equal to `40 * 3600 = 144,000` or 0.144 million executions per hour. In this case, the total (grant-free) hourly cost of executions `0.144 * $0.40`, which is `$0.0576` per hour.

    In this scenario, the total hourly cost of running on-demand a single instance is `$0.1872 + $0.0576 = $0.245 USD`. 

**Consumption plan**

The execution _cost_ of a single function execution is measured in _GB-seconds_. Execution cost is calculated by combining memory usage with execution time. A function that runs longer costs more, as does a function that consumes more memory. 

Consider a case where the amount of memory used by the function stays constant. In this case, calculating the cost is simple multiplication. For example, if your function consumes 0.5 GB for 3 seconds, the execution cost is `0.5GB * 3s = 1.5 GB-seconds`. 

Because memory usage changes over time, the calculation is essentially the integral of memory usage over time. The system performs this calculation by sampling the memory usage of the process (along with child processes) at regular intervals. As mentioned on the [pricing page], memory usage is rounded up to the nearest 128-MB bucket. When your process uses 160 MB, you pay for 256 MB. The calculation takes into account concurrency, which is multiple concurrent function executions in the same process.

> **Note**
> While CPU usage isn't directly considered in execution cost, it can affect the cost when it influences the execution time of the function.

For an HTTP-triggered function, when an error occurs before your function code begins to execute, you aren't charged for an execution. This means that 401 responses from the platform due to API key validation or the App Service Authentication / Authorization feature don't count against your execution cost. Similarly, 5xx status code responses aren't counted when they occur in the platform before your function processes the request. A 5xx response generated by the platform after your function code starts to execute is still counted as an execution, even when the error isn't raised from your function code.

---
