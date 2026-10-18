---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_azure_cli/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a function in Azure from the command line - Prerequisites

[← overview](<_index.md>) · [Install the Azure Functions Core Tools →](<02_Install_the_Azure_Functions_Core_T.md>) · section 1/12 of [Quickstart: Create a function in Azure from the command line](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/12)** - Learn how to use command line tools, such as Azure Functions Core Tools, to create a function code project, create Azure resources, and publish function code to run in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

+ An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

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
+ [Go 1.24](https://go.dev/dl/) or later.

+ [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/01_Install_the_Azure_Functions_Core_T.md#install-the-azure-functions-core-tools>) version `4.12` or later. Run `func --version` to verify your installed version.

+ [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) version `2.87.0` or later. Run `az version` to verify your installed version.
+ Rust toolchain using [rustup](https://www.rust-lang.org/tools/install). Use the `rustc --version` command to check your version.  
+ [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)

+ The [`jq` command line JSON processor](https://jqlang.org/download/), used to parse JSON output, and is also available in Azure Cloud Shell.
