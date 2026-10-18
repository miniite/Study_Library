---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions error handling and retries

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to handle errors and retry events in Azure Functions, with links to specific binding errors, including information on retry policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Handling errors in Azure Functions helps you avoid lost data, avoid missed events, and monitor the health of your application. It's also an important way to help you understand the retry behaviors of event-based triggers.

This article describes general strategies for error handling and the available retry strategies.

> **Important**
> The preview of retry policy support for certain triggers was removed in December 2022. Retry policies for supported triggers are now in general availability (GA). The [Retries](#retries) section of this article lists extensions that currently support retry policies.

## Sections (read in order)

1. [Handling errors](<01_Handling_errors.md>)
2. [Retries](<02_Retries.md>)
3. [Retry policies](<03_Retry_policies.md>)
4. [Retry policies - Retry strategies](<04_Retry_policies_Retry_strategies.md>)
5. [Retry policies - Maximum retry counts](<05_Retry_policies_Maximum_retry_count.md>)
6. [Retry policies - Retry examples](<06_Retry_policies_Retry_examples.md>)
7. [Binding error codes](<07_Binding_error_codes.md>)
