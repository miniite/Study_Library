---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_best_practices/04_Write_robust_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliable Azure Functions - Write robust functions

[← Optimize deployments](<03_Optimize_deployments.md>) · [Consider concurrency →](<05_Consider_concurrency.md>) · section 4/7 of [Best practices for reliable Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn best practices for designing, deploying, and maintaining efficient function code running in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices](https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow design principles that help with the general performance and availability of your functions. These principles include:

- [Avoid long running functions](<../performance_reliability/01_Avoid_long_running_functions.md#avoid-long-running-functions>)
- [Plan cross-function communication](<../performance_reliability/02_Cross_function_communication.md#cross-function-communication>)
- [Write functions to be stateless](<../performance_reliability/03_Write_functions_to_be_stateless.md#write-functions-to-be-stateless>)
- [Write defensive functions](<../performance_reliability/04_Write_defensive_functions.md#write-defensive-functions>)

Transient failures are common in cloud computing, so use a [retry pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) when accessing cloud-based resources. Many triggers and bindings already implement retry.

Prioritize integration testing by continuously testing your functions in the context of the full application and in your build automation pipelines.

## Design for security

Consider security during the planning phase, not after your functions are ready. For more information, see [Securing Azure Functions](<../security_concepts/_index.md>).
