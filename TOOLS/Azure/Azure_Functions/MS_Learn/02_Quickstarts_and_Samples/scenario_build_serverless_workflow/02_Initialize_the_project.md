---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_build_serverless_workflow/02_Initialize_the_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build a serverless workflow using Durable Functions - Initialize the project

[← Prerequisites](<01_Prerequisites.md>) · [Provision Azure resources →](<03_Provision_Azure_resources.md>) · section 2/6 of [Quickstart: Build a serverless workflow using Durable Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a Durable Functions project to a Flex Consumption plan on Azure Functions. The project demonstrates the fan-out/fan-in pattern.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `azd init` command to create a local Durable Functions code project from a template.

1. In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
    ```console
    azd init --template durable-functions-quickstart-dotnet-azd -e dfquickstart-dotnet
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/durable-functions-quickstart-dotnet-azd) and initializes the project in a new folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure. 

1. Change to the project directory and then navigate to the `fanoutfanin` app folder:

    ```console
    cd durable-functions-quickstart-dotnet-azd/fanoutfanin
    ```
1. In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
    ```console
    azd init --template durable-functions-quickstart-python-azd -e dfquickstart-python
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/durable-functions-quickstart-python-azd) and initializes the project in a new folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure. 

1. Change to the project directory and then navigate to the `src` app folder:

    ```console
    cd durable-functions-quickstart-python-azd/src
    ```
1. In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
    ```console
    azd init --template durable-functions-quickstart-typescript-azd -e dfquickstart-typescript
    ```
        
    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/durable-functions-quickstart-typescript-azd) and initializes the project in a new folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure. 

1. Change to the project directory and then navigate to the `src` app folder:

    ```console
    cd durable-functions-quickstart-typescript-azd/src
    ```
1. In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
    ```console
    azd init --template durable-functions-quickstart-java-azd -e dfquickstart-java
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/durable-functions-quickstart-java-azd) and initializes the project in a new folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure. 

1. Change to the project directory:

    ```console
    cd durable-functions-quickstart-java-azd
    ```

1. In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
    ```console
    azd init --template durable-functions-quickstart-javascript-azd -e dfquickstart-javascript
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/durable-functions-quickstart-javascript-azd) and initializes the project in a new folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure. 

1. Change to the project directory and then navigate to the `src` app folder:

    ```console
    cd durable-functions-quickstart-javascript-azd/src
    ```
1. In your local terminal or command prompt, run this `azd init` command in an empty folder:
 
    ```console
    azd init --template durable-functions-quickstart-powershell-azd -e dfquickstart-powershell
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/durable-functions-quickstart-powershell-azd) and initializes the project in a new folder. The `-e` flag sets a name for the current environment. In `azd`, the environment maintains a unique deployment context for your app, and you can define more than one. The environment name is also used in the name of the resource group you create in Azure. 

1. Change to the project directory and then navigate to the `src` app folder:

    ```console
    cd durable-functions-quickstart-powershell-azd/src
    ```
