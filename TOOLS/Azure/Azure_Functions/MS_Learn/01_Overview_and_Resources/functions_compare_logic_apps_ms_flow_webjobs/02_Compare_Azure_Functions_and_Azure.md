---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_compare_logic_apps_ms_flow_webjobs/02_Compare_Azure_Functions_and_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Choose the right integration and automation services in Azure - Compare Azure Functions and Azure Logic Apps

[← Compare Azure Logic Apps and Microsoft Power Automate](<01_Compare_Azure_Logic_Apps_and_Micro.md>) · [Compare Functions and WebJobs →](<03_Compare_Functions_and_WebJobs.md>) · section 2/3 of [Choose the right integration and automation services in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Compare Microsoft cloud services that are optimized for integration tasks: Power Automate, Logic Apps, Functions, and WebJobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These Azure services allow you to build and run serverless workloads. Azure Functions is a serverless compute service, while Azure Logic Apps is a serverless workflow integration platform. Both can create complex *orchestrations*. An orchestration is a collection of functions. In Azure Logic Apps, a workflow coordinates operations called *actions*. For example, to process a batch of orders, you might execute many instances of a function in parallel, wait for all instances to finish, and then execute a function that computes a result on the aggregate.

For Azure Functions, you develop orchestrations by writing code and using the [Durable Functions extension](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/what-is-durable-task). For Azure Logic Apps, you create workflows by using a visual designer or by editing the underlying JSON workflow definition. For Standard workflows, you can also [use the Azure Logic Apps Standard SDK to create workflows in C#](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/standard-sdk/create-workflows-with-csharp). This code-first option is currently in preview. For automated deployment, Azure Logic Apps supports Azure Resource Manager templates.

You can mix and match services when you build an orchestration. For example, you can call functions from logic app workflows and call logic app workflows from functions. Choose how to build each orchestration based on the services' capabilities or your personal preference. The following table lists some key differences between these services:

|     | Durable Functions | Azure Logic Apps |
| --- | ----------------- | ---------------- |
| **Development** | Code-first (imperative) | Designer-first (declarative). Standard workflows also support code-first C# development in preview. |
| **Connectivity** | - [A dozen built-in binding types](<../../05_Triggers_and_Bindings/functions_triggers_bindings/02_Supported_bindings.md#supported-bindings>) <br>- Write code for custom bindings | - [1,400+ prebuilt connectors with triggers and actions](https://learn.microsoft.com/en-us/connectors/connector-reference/connector-reference-logicapps-connectors) <br>- [Enterprise Integration Pack for B2B scenarios](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/logic-apps-enterprise-integration-overview) <br>- [Custom connectors](https://learn.microsoft.com/en-us/connectors/custom-connectors/) |
| **Actions** | Each activity is an Azure function; write code for activity functions | [1,400+ prebuilt connectors with triggers and actions](https://learn.microsoft.com/en-us/connectors/connector-reference/connector-reference-logicapps-connectors) |
| **Monitoring** | [Azure Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) | - [Azure portal](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/view-workflow-status-run-history) <br>- [Azure Monitor Logs](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/monitor-workflows-collect-diagnostic-data) <br>- [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/healthy-unhealthy-resource) <br>- [Azure Application Insights for Standard workflows](https://learn.microsoft.com/en-us/azure/logic-apps/create-single-tenant-workflows-azure-portal#enable-or-open-application-insights-after-deployment) <br>- [Health Check for Standard workflows](https://learn.microsoft.com/en-us/azure/logic-apps/monitor-health-standard-workflows) <br><br>For more information, see [Monitor workflows in Azure Logic Apps](https://learn.microsoft.com/en-us/azure/logic-apps/monitor-logic-apps-overview). |
| **Management** | - [REST API](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-http-api) <br>- [Visual Studio](https://learn.microsoft.com/en-us/visualstudio/azure/vs-azure-tools-resources-managing-with-cloud-explorer) | - [Azure portal](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/quickstart-create-example-consumption-workflow) <br>- [Visual Studio Code](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/create-standard-workflows-visual-studio-code) <br>- [REST API](https://learn.microsoft.com/en-us/rest/api/logic/) <br>- [PowerShell](https://learn.microsoft.com/en-us/powershell/module/az.logicapp) <br>- [Azure CLI (Standard workflows)](https://learn.microsoft.com/en-us/cli/azure/logicapp) <br>- [Azure CLI (Consumption workflows)](https://learn.microsoft.com/en-us/cli/azure/logic) |
| **Execution context** | Can run [locally](<../../08_Deployment_and_Integration/functions_kubernetes_keda.md>) or in the cloud | Consumption and Standard workflows can run in Azure. You can locally develop, debug, and test Standard workflows in Visual Studio Code. You can also deploy Standard workflows to partially connected environments on infrastructure that you control. For more information, see [What is Azure Logic Apps?](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/logic-apps-overview#resource-environment-differences). |

<a name="function"></a>
