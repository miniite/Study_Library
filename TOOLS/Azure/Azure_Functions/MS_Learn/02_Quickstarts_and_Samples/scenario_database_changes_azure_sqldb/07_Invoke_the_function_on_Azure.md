---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_database_changes_azure_sqldb/07_Invoke_the_function_on_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to Azure SQL Database changes using Azure Functions - Invoke the function on Azure

[← Run the function locally](<06_Run_the_function_locally.md>) · [overview ↑](<_index.md>) · section 7/7 of [Quickstart: Respond to Azure SQL Database changes using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure. The project features an Azure SQL Database trigger function that runs in response to changes in a SQL table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In Visual Studio Code, press <kbd>F1</kbd> and in the command palette search for and run the command `Azure: Open in portal`, select `Function app`, and choose your new app. Sign in with your Azure account, if necessary.

1. Select **Log stream** in the left pane, which connects to the Application Insights logs for your app.

1. Return to Visual Studio Code to run both the functions in Azure.

**HTTP trigger**

1. Press <kbd>F1</kbd> to open the command palette, search for and run the command `Azure Functions: Execute Function Now...`.

1. Search for and select your remote function app from the list, then select the HTTP trigger function.

1. As before, paste your JSON object data in **Enter payload body** and press <kbd>Enter</kbd>.

    ::: code language="json" source="~/functions-scenarios-quickstart-sql/test.http" range="5-11" :::

    To perform an `INSERT` instead of an `UPDATE`, replace the `id` with a new GUID value.

1. Return to the portal and view the execution output in the log window.

**SQL trigger**

To verify the SQL trigger:

1. With the app running, return to the previous INSERT query tab.

1. Replace the existing `INSERT` command with this new one and select the **Execute query** button:

    ```sql
    INSERT INTO [dbo].[ToDo] ([id], [order], [title], [url], [completed])
    VALUES (
        '44444444-4444-4444-4444-444444444444',
        1,
        'Test Todo Item',
        'https://example.com',
        0
    );
    ```

1. Return to the portal and view the execution output in the log window.

---

## Clean up resources

When you're done working with your function app and related resources, you can use this command to delete the function app and its related resources from Azure and avoid incurring any further costs:

```console
azd down --no-prompt
```

>**Note**
>The `--no-prompt` option instructs `azd` to delete your resource group without a confirmation from you.
>
>This command doesn't affect your local code project.

## Related articles

+ [Azure Functions scenarios](<../../01_Overview_and_Resources/functions_scenarios/_index.md>)
+ [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)
+ [Azure Developer CLI (azd)](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/)
+ [azd reference](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/reference)
+ [Azure Functions development using Visual Studio Code](<../../04_Languages_and_Development/functions_develop_vs_code/_index.md>)
+ [Code and test Azure Functions locally](<../../04_Languages_and_Development/functions_develop_local/_index.md>)
+ [SQL bindings extension reference](<../../05_Triggers_and_Bindings/functions_bindings_azure_sql/_index.md>)
+ [Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/)
