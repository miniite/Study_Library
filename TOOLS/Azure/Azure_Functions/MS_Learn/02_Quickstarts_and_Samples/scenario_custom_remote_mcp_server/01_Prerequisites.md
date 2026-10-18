---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_custom_remote_mcp_server/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-custom-remote-mcp-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build a custom remote MCP server using Azure Functions - Prerequisites

[← overview](<_index.md>) · [Initialize the project →](<02_Initialize_the_project.md>) · section 1/5 of [Quickstart: Build a custom remote MCP server using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to create and deploy a custom Model Context Protocol (MCP) server using Azure Functions. This quickstart uses the Azure Developer CLI to deploy an MCP server project that enables AI clients to access custom tools hosted on the Azure Functions Flex Consumption plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-custom-remote-mcp-server](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-custom-remote-mcp-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

+ [.NET 8.0 SDK](https://dotnet.microsoft.com/download)
+ [Java 17 Developer Kit](https://learn.microsoft.com/en-us/azure/developer/java/fundamentals/java-support-on-azure)
    + If you use another [supported version of Java](<../../04_Languages_and_Development/supported_languages/01_Languages_by_runtime_version.md#languages-by-runtime-version>), update the project's `pom.xml` file.
    + Set the `JAVA_HOME` environment variable to the install location of the correct version of the Java Development Kit (JDK).
+ [Apache Maven 3.8.x](https://maven.apache.org)
+ [Node.js 22](https://nodejs.org/)

+ [Python 3.11](https://www.python.org/)
+ [Visual Studio Code](https://code.visualstudio.com/) with these extensions:

    + [Azure Functions extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions). This extension requires [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) and attempts to install it when not available.

    + [Azure Developer CLI extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.azure-dev).

+ [Azurite storage emulator](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-install-azurite#install-azurite)

+ [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). You can also run Azure CLI commands in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/azure-functions/../cloud-shell/overview).

+ An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
