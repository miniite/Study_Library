---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_database_changes_azure_sqldb/02_Initialize_the_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to Azure SQL Database changes using Azure Functions - Initialize the project

[← Prerequisites](<01_Prerequisites.md>) · [Create Azure resources →](<03_Create_Azure_resources.md>) · section 2/7 of [Quickstart: Respond to Azure SQL Database changes using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure. The project features an Azure SQL Database trigger function that runs in response to changes in a SQL table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the Azure Developer CLI (`azd`) to create a local Azure Functions code project from a template.
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-dotnet-azd-sql -e sqldbchanges
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-sql) and initializes the project in a new folder. In `azd`, the environment is used to maintain a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

1. Change to the project directory:

    ```console
    cd functions-quickstart-dotnet-azd-sql
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-python-azd-sql -e sqldbchanges
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-python-azd-sql) and initializes the project in a new folder. In `azd`, the environment is used to maintain a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

1. Change to the project directory:

    ```console
    cd functions-quickstart-python-azd-sql
    ```
1. From a terminal, run this `azd init` command to create a local project from the template:

    ```console
    azd init --template functions-quickstart-typescript-azd-sql -e sqldbchanges
    ```

    This command pulls the project files from the [template repository](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-sql) and initializes the project in a new folder. In `azd`, the environment is used to maintain a unique deployment context for your app, and you can define more than one. It's also part of the name of the resource group you create in Azure.

1. Change to the project directory:

    ```console
    cd functions-quickstart-typescript-azd-sql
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

Before you can run your app locally, you must create the resources in Azure.
