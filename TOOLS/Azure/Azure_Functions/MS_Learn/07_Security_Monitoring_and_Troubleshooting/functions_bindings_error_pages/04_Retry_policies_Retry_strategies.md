---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/04_Retry_policies_Retry_strategies"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions error handling and retries - Retry policies - Retry strategies

[← Retry policies](<03_Retry_policies.md>) · [Retry policies - Maximum retry counts →](<05_Retry_policies_Maximum_retry_count.md>) · section 4/7 of [Azure Functions error handling and retries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to handle errors and retry events in Azure Functions, with links to specific binding errors, including information on retry policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure two retry strategies that are supported by policy:

**Fixed delay**

A specified amount of time is allowed to elapse between each retry.

**Exponential backoff**

The first retry waits for the minimum delay. On subsequent retries, time is added exponentially to the initial duration for each retry, until the maximum delay is reached. Exponential back-off adds some small randomization to delays to stagger retries in high-throughput scenarios.

---

When you use a Consumption plan, you're billed only for the time that your function code is running. You aren't billed for the wait time between executions in either of these retry strategies.
