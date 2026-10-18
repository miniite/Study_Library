---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/01_Handling_errors"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions error handling and retries - Handling errors

[← overview](<_index.md>) · [Retries →](<02_Retries.md>) · section 1/7 of [Azure Functions error handling and retries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to handle errors and retry events in Azure Functions, with links to specific binding errors, including information on retry policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Errors that occur in an Azure function can come from:

- Use of built-in Azure Functions [triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>).
- Calls to APIs of underlying Azure services.
- Calls to REST endpoints.
- Calls to client libraries, packages, or non-Microsoft APIs.

To avoid loss of data or missed messages, you should practice good error handling. This table describes some recommended error-handling practices and provides links to more information:

| Recommendation | Details |
| ---- | ---- |
| Enable Application Insights | Azure Functions integrates with Application Insights to collect error data, performance data, and runtime logs. Use Application Insights to discover and better understand errors that occur in your function executions. To learn more, see [Monitor executions in Azure Functions](<../functions_monitoring/_index.md>). |
| Use structured error handling | Capturing and logging errors is critical to monitoring the health of your application. The topmost level of any function code should include a try/catch block. In the catch block, you can capture and log errors. For information about what errors bindings might raise, see [Binding error codes](#binding-error-codes) in this article. Depending on your specific retry strategy, you might also raise a new exception to run the function again.  |
| Plan your retry strategy | Several binding extensions in Azure Functions provide built-in support for retries. Others let you define retry policies that the Azure Functions runtime implements. For triggers that don't provide retry behaviors, consider implementing your own retry scheme. For more information, see [Retries](#retries) in this article.|
| Design for idempotency | The occurrence of errors when you're processing data can be a problem for your functions, especially when you're processing messages. It's important to consider what happens when the error occurs and how to avoid duplicate processing. To learn more, see [Designing Azure Functions for identical input](<../../05_Triggers_and_Bindings/functions_idempotent.md>). |

> **Tip**
> When you use output bindings, you can't handle errors that occur from accessing the remote service. Because of this behavior, you should validate all data passed to your output bindings to avoid raising any known exceptions. If you must be able to handle such exceptions in your function code, you should access the remote service by using the client SDK instead of relying on output bindings.
