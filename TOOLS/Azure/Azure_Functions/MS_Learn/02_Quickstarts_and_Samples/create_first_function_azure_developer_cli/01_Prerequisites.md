---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build a scalable web API using Azure Functions - Prerequisites

[← overview](<_index.md>) · [Initialize the project →](<02_Initialize_the_project.md>) · section 1/6 of [Quickstart: Build a scalable web API using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a scalable web API project to a Flex Consumption plan on Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

+ An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

+ [Azure Developer CLI](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/install-azd)

+ [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/01_Install_the_Azure_Functions_Core_T.md#install-the-azure-functions-core-tools>)

+ [.NET 8.0 SDK](https://dotnet.microsoft.com/download)

+ [Azurite storage emulator](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/storage/common/storage-install-azurite#install-azurite) 
+ [Java 17 Developer Kit](https://learn.microsoft.com/en-us/azure/developer/java/fundamentals/java-support-on-azure)
    + If you use another [supported version of Java](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/supported-languages#languages-by-runtime-version), you must update the project's pom.xml file. 
    + The `JAVA_HOME` environment variable must be set to the install location of the correct version of the Java Development Kit (JDK).
+ [Apache Maven 3.8.x](https://maven.apache.org)  
+ [Node.js 22](https://nodejs.org/)  
+ [PowerShell 7.6](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell)

+ [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
+ [Python 3.11](https://www.python.org/)

+ [Azurite storage emulator](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/storage/common/storage-use-azurite)

+ A [secure HTTP test tool](<../../04_Languages_and_Development/functions_develop_local/05_HTTP_test_tools.md#http-test-tools>) for sending requests with JSON payloads to your function endpoints. This article uses `curl`.
