---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_sql_input/09_Examples_HTTP_trigger_get_row_by_I"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure SQL input binding for Azure Functions - Examples - HTTP trigger, get row by ID from query string

[← Examples - HTTP trigger, get multiple rows](<08_Examples_HTTP_trigger_get_multiple.md>) · [Examples - HTTP trigger, delete rows →](<10_Examples_HTTP_trigger_delete_rows.md>) · section 9/25 of [Azure SQL input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/25)** - Learn to use the Azure SQL input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows a SQL input binding in a Java function that is [triggered by an HTTP](<../functions_bindings_http_webhook_trigger/_index.md>) request. It reads from a query, which is filtered by a parameter from the query string, and it returns the row in the HTTP response.

```java
public class GetToDoItem {
    @FunctionName("GetToDoItem")
    public HttpResponseMessage run(
            @HttpTrigger(
                name = "req",
                methods = {HttpMethod.GET},
                authLevel = AuthorizationLevel.ANONYMOUS)
                HttpRequestMessage<Optional<String>> request,
            @SQLInput(
                name = "toDoItems",
                commandText = "SELECT * FROM dbo.ToDo",
                commandType = "Text",
                parameters = "@Id={Query.id}",
                connectionStringSetting = "SqlConnectionString")
                ToDoItem[] toDoItems) {
        ToDoItem toDoItem = toDoItems[0];
        return request.createResponseBuilder(HttpStatus.OK).header("Content-Type", "application/json").body(toDoItem).build();
    }
}
```

<a id="http-trigger-delete-one-or-multiple-rows-java"></a>
