---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/monitor_functions_opentelemetry_distributed_t"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Monitor Azure Functions with OpenTelemetry distributed tracing

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to implement OpenTelemetry distributed tracing across multiple function calls in your function app. See how to monitor function calls, track performance, and gain observability into your serverless applications using Application Insights integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing](https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article demonstrates OpenTelemetry support in Azure Function, which enables distributed tracing across multiple function calls by using integrated Application Insights and OpenTelemetry support. To help you get started, an Azure Developer CLI (`azd`) template is used to create your code project as well as the Azure deployment in which to run your app.  

In this tutorial, you use the `azd` tool to:

> [!div class="checklist"]
> * Initialize an OpenTelemetry-enabled project from a template.
> * Review the code that enables OpenTelemetry integration. 
> * Run and verify your OpenTelemetry-enabled app locally.
> * Create a function app and related resources in Azure.
> * Deploy your code project to the function app in Azure.
> * Verify distributed tracing in Application Insights.

The required Azure resources created by this template follow current best practices for secure and scalable function app deployments in Azure. The same `azd` command also deploys your code project to your new function app in Azure.

By default, the Flex Consumption plan follows a _pay-for-what-you-use_ billing model, which means completing this quickstart incurs a small cost of a few USD cents or less in your Azure account.
> **Important**
> This article currently doesn't support PowerShell.

## Sections (read in order)

1. [Prerequisites + Initialize the project](<01_Prerequisites_Initialize_the_proje.md>)
2. [Review the code - OpenTelemetry configuration](<02_Review_the_code_OpenTelemetry_conf.md>)
3. [Review the code - Dependencies for OpenTelemetry](<03_Review_the_code_Dependencies_for_O.md>)
4. [Review the code - Function implementation](<04_Review_the_code_Function_implement.md>)
5. [Review the code - Distributed tracing flow](<05_Review_the_code_Distributed_tracin.md>)
6. [Deploy to Azure](<06_Deploy_to_Azure.md>)
7. [Test distributed tracing](<07_Test_distributed_tracing.md>)
