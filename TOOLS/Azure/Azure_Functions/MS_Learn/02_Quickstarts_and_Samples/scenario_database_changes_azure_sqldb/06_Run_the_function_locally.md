---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_database_changes_azure_sqldb/06_Run_the_function_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to Azure SQL Database changes using Azure Functions - Run the function locally

[← Connect to the SQL database](<05_Connect_to_the_SQL_database.md>) · [Invoke the function on Azure →](<07_Invoke_the_function_on_Azure.md>) · section 6/7 of [Quickstart: Respond to Azure SQL Database changes using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure. The project features an Azure SQL Database trigger function that runs in response to changes in a SQL table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Visual Studio Code integrates with [Azure Functions Core tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) to let you run this project on your local development computer before you publish to your new function app in Azure.

1. Press <kbd>F1</kbd> and in the command palette search for and run the command `Azurite: Start`.

1. To start the function locally, press <kbd>F5</kbd> or the **Run and Debug** icon in the left-hand side Activity bar.

    The **Terminal** panel displays the output from Core Tools. Your app starts in the **Terminal** panel, and you can see the name of the function that's running locally.

With the app running, you can verify and debug both function triggers.

**HTTP trigger**

To verify the HTTP trigger function that writes to a SQL output binding:

1. Copy this JSON object, which you can also find in the `test.http` project file:

    ::: code language="json" source="~/functions-scenarios-quickstart-sql/test.http" range="5-11" :::

    This data represents a row that you insert in your SQL database when you call the HTTP endpoint. The output binding translates the data object into an `INSERT` operation in the database.

1. With the app running, in the **Azure** view under **Workspace** expand **Local project** > **Functions**.

1. Right-select your HTTP function (or <kbd>Ctrl</kbd>+click on macOS), select **Execute function now**, paste the copied JSON data, and press <kbd>Enter</kbd>.

    The function handles the HTTP request and writes the item to the connected SQL database and returns the created object.

1. Back in the SQL Server explorer, right-select the `ToDo` table (or <kbd>Ctrl</kbd>+click on macOS), and choose **Select Top 1000**. When the query executes, it returns the inserted or updated row.

1. Repeat Step 3 and resend the same data object with the same ID. This time, the output binding performs an `UPDATE` operation instead of an `INSERT` and modifies the existing row in the database.

**SQL trigger**

To verify the SQL trigger:

1. With the app running, return to the SQL Server explorer, right-select the database (or <kbd>Ctrl</kbd>+click on macOS), and select **New Query**.

1. Paste this `INSERT` command in the new query window and select the **Execute query** button:

    ```sql
    INSERT INTO [dbo].[ToDo] ([id], [order], [title], [url], [completed])
    VALUES (
        '22222222-2222-2222-2222-222222222222',
        1,
        'Test Todo Item',
        'https://contoso.com',
        0
    );
    ```

    Note in the terminal window that the SQL trigger executes and logs the insert.

1. Replace the query with this `UPDATE` command that changes the `completed` column value to `1` for the row you just added:

    ```sql
    UPDATE [dbo].[ToDo]
    SET [completed] = 1
    WHERE [id] = '22222222-2222-2222-2222-222222222222';
    ```

    Note again in the terminal window that the SQL trigger executes on the update.

---

When you're done, type <kbd>Ctrl</kbd>+<kbd>C</kbd> in the terminal to stop the Core Tools process.

## Deploy to Azure

You can run the `azd deploy` command from Visual Studio Code to deploy the project code to your already provisioned resources in Azure.

1. Press <kbd>F1</kbd> to open the command palette, search for and run the command `Azure Developer CLI (azd): Deploy to Azure (deploy)`.

    The `azd deploy` command packages and deploys your code to the deployment container. The app is then started and runs in the deployed package.

1. After the command completes successfully, your app is running in Azure. Make a note of the `Endpoint` value, which is the URL of your function app running in Azure.
