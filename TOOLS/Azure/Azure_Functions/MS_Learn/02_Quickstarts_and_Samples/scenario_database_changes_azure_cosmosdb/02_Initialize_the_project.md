---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_database_changes_azure_cosmosdb/02_Initialize_the_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-cosmosdb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to database changes in Azure Cosmos DB using Azure Functions - Initialize the project

[← Prerequisites](<01_Prerequisites.md>) · [Create Azure resources →](<03_Create_Azure_resources.md>) · section 2/6 of [Quickstart: Respond to database changes in Azure Cosmos DB using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure. The project features an Azure Cosmos DB trigger function that runs in response to changes in an Azure Cosmos DB database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-cosmosdb](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-cosmosdb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the Azure Developer CLI (`azd`) to create a local Azure Functions code project from a template.

1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-dotnet-azd-cosmosdb -e cosmosdbchanges-dotnet
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-cosmosdb) and initializes the project in a new folder. In `azd`, the environment is used to maintain a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

1. Change to the project directory:

    ```console
    cd functions-quickstart-dotnet-azd-cosmosdb
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-java-azd-cosmosdb -e cosmosdbchanges-java
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-java-azd-cosmosdb) and initializes the project in a new folder. In `azd`, the environment is used to maintain a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

1. Change to the project directory:

    ```console
    cd functions-quickstart-java-azd-cosmosdb
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-javascript-azd-cosmosdb -e cosmosdbchanges-js
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-cosmosdb) and initializes the project in a new folder. In `azd`, the environment is used to maintain a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

1. Change to the project directory:

    ```console
    cd functions-quickstart-javascript-azd-cosmosdb
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-powershell-azd-cosmosdb -e cosmosdbchanges-ps
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-cosmosdb) and initializes the project in a new folder. In `azd`, the environment is used to maintain a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

1. Change to the project directory:

    ```console
    cd functions-quickstart-powershell-azd-cosmosdb
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-typescript-azd-cosmosdb -e cosmosdbchanges-ts
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-cosmosdb) and initializes the project in a new folder. In `azd`, the environment is used to maintain a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

1. Change to the project directory:

    ```console
    cd functions-quickstart-typescript-azd-cosmosdb
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-python-azd-cosmosdb -e cosmosdbchanges-py
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-python-azd-cosmosdb) and initializes the project in a new folder. In `azd`, the environment is used to maintain a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

1. Change to the project directory:

    ```console
    cd functions-quickstart-python-azd-cosmosdb
    ```

3. Run this command, depending on your local operating system, to grant configuration scripts the required permissions:

    ### [Linux/macOS](#tab/linux)

    Run this command with sufficient privileges:

    ```bash
    chmod +x ./infra/scripts/*.sh
    ```

    ### [Windows](#tab/windows-cmd)

    Run this command from the Windows command prompt:

    ```cmd
    pwsh -Command "Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser"
    ```

    If prompted, select **Yes** to approve the policy change.

    ---

4. Open the project in Visual Studio Code:

    ```console
    code .
    ```

Before you can run your app locally, you must create the resources in Azure. This project doesn't use local emulation for Azure Cosmos DB.
