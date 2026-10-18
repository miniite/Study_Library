---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_host_mcp_server_sdks/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Host servers built with MCP SDKs on Azure Functions - Prerequisites

[← overview](<_index.md>) · [Get started with a sample project →](<02_Get_started_with_a_sample_project.md>) · section 1/6 of [Quickstart: Host servers built with MCP SDKs on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to host servers built with Anthropic MCP SDKs on Azure Functions. This quickstart shows how to deploy MCP SDK based servers as custom handlers in Azure Functions, using serverless scale and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

+ [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

+ [Node.js 22](https://nodejs.org/) or above  
+ [Python 3.11](https://www.python.org/) or above
+ [uv](https://docs.astral.sh/uv/getting-started/installation/) for Python package management
+ [Visual Studio Code](https://code.visualstudio.com/) with these extensions:

    + [Azure Functions extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions). This extension requires [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) v4.5.0 or above and attempts to install it when not available. 

    + [Azure Developer CLI extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.azure-dev).

+ [Azure Developer CLI](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/install-azd) v1.17.2 or above

+ [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). You can also run Azure CLI commands in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/azure-functions/../cloud-shell/overview).

+ An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

> **Note**
> This sample requires that you have permission to create a [Microsoft Entra app](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-available-permissions#create-and-delete) in the Azure subscription you use.
