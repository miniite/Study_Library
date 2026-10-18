---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_hybrid_powershell"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managing hybrid environments with PowerShell in Azure Functions and App Service Hybrid Connections

**Learn page, split into 6 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Hybrid Connections in Azure Relay to connect a PowerShell function app to on-premises resources, which can then be used to remotely manage the on-premises resource.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure App Service Hybrid Connections feature enables access to resources in other networks. You can learn more about this capability in the [Hybrid Connections](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-hybrid-connections) documentation. This article describes how to use this capability to run PowerShell functions that target an on-premises server. This server can then be used to manage all resources in the on-premises environment from an Azure PowerShell function.

## Sections (read in order)

1. [Configure an on-premises server for PowerShell remoting](<01_Configure_an_on_premises_server_fo.md>)
2. [Create a PowerShell function app in the portal](<02_Create_a_PowerShell_function_app_i.md>)
3. [Create a hybrid connection for the function app](<03_Create_a_hybrid_connection_for_the.md>)
4. [Download and install the hybrid connection](<04_Download_and_install_the_hybrid_co.md>)
5. [Test the function](<05_Test_the_function.md>)
6. [Managing other systems on-premises](<06_Managing_other_systems_on_premises.md>)
