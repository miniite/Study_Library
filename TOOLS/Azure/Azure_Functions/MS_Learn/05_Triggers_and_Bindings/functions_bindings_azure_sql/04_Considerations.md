---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_sql/04_Considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure SQL bindings for Azure Functions overview - Considerations

[← Connections](<03_Connections.md>) · [overview ↑](<_index.md>) · section 4/4 of [Azure SQL bindings for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Understand how to use Azure SQL bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Azure SQL binding supports version 4.x and later of the Functions runtime.
- Source code for the Azure SQL bindings can be found in [this GitHub repository](https://github.com/Azure/azure-functions-sql-extension).
- This binding requires connectivity to an Azure SQL or SQL Server database.
- Output bindings against tables with columns of data types `NTEXT`, `TEXT`, or `IMAGE` aren't supported and data upserts will fail. These types [will be removed](https://learn.microsoft.com/en-us/sql/t-sql/data-types/ntext-text-and-image-transact-sql) in a future version of SQL Server and aren't compatible with the `OPENJSON` function used by this Azure Functions binding.
- Use [managed identities](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/authentication-azure-ad-user-assigned-managed-identity) instead of usernames and passwords.
- Consider using an [Azure Key Value](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references) to store application settings.

## Samples

In addition to the samples for C#, Java, JavaScript, PowerShell, and Python available in the [Azure SQL bindings GitHub repository](https://github.com/Azure/azure-functions-sql-extension/tree/main/samples), more are available in Azure Samples:

- [ToDo API sample with Azure SQL bindings (C#)](https://learn.microsoft.com/en-us/samples/azure-samples/azure-sql-binding-func-dotnet-todo/todo-backend-dotnet-azure-sql-bindings-azure-functions/)
- [Use SQL bindings in Azure Stream Analytics](https://learn.microsoft.com/en-us/azure/azure-functions/../stream-analytics/sql-database-upsert#option-1-update-by-key-with-the-azure-function-sql-binding)

## Next steps

- [Read data from a database (Input binding)](<../functions_bindings_azure_sql_input/_index.md>)
- [Save data to a database (Output binding)](<../functions_bindings_azure_sql_output.md>)
- [Run a function when data is changed in a SQL table (Trigger)](<../functions_bindings_azure_sql_trigger/_index.md>)
- [Learn how to connect Azure Function to Azure SQL with managed identity](<../../03_Tutorials/functions_identity_access_azure_sql_with_mana.md>)

[core tools]: ./functions-run-local.md
[extension bundle]: ./extension-bundles.md
[Azure Tools extension]: https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack
