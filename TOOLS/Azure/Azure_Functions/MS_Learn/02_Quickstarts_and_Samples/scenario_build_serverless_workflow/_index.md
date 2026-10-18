---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_build_serverless_workflow"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build a serverless workflow using Durable Functions

**Learn page, split into 6 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a Durable Functions project to a Flex Consumption plan on Azure Functions. The project demonstrates the fan-out/fan-in pattern.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this quickstart, you use Azure Developer command-line tools to build a serverless workflow that orchestrates multiple tasks running in parallel. You create resources in Azure, verify the code locally, and then deploy it to a new serverless function app running in a Flex Consumption plan in Azure Functions.

The project uses the Azure Developer CLI (azd) to simplify deploying your code to Azure. This deployment follows current best practices for secure and scalable Azure Functions deployments. This quickstart demonstrates the **fan-out/fan-in** pattern in [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/what-is-durable-task), an extension that orchestrates stateful workflows with durable execution. The sample uses the [Durable Task Scheduler](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/scheduler/durable-task-scheduler), a fully managed backend for Durable Functions that replaces the Azure Storage backend. The sample fetches article titles in parallel—the orchestration fans out to multiple activities running concurrently, then fans back in to aggregate the results.

By default, the Flex Consumption plan follows a _pay-for-what-you-use_ billing model, which means completing this quickstart incurs a small cost of a few USD cents or less in your Azure account.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Initialize the project](<02_Initialize_the_project.md>)
3. [Provision Azure resources](<03_Provision_Azure_resources.md>)
4. [Run in your local environment](<04_Run_in_your_local_environment.md>)
5. [Review the code (optional)](<05_Review_the_code_optional.md>)
6. [Invoke the function on Azure](<06_Invoke_the_function_on_Azure.md>)
