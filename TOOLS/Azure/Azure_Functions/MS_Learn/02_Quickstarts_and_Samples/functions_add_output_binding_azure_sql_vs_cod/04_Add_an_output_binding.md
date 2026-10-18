---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_azure_sql_vs_cod/04_Add_an_output_binding"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-azure-sql-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure SQL Database using Visual Studio Code - Add an output binding

[← Register binding extensions](<03_Register_binding_extensions.md>) · [Add code that uses the output binding →](<05_Add_code_that_uses_the_output_bind.md>) · section 4/9 of [Connect Azure Functions to Azure SQL Database using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn how to connect Azure Functions to Azure SQL Database by adding an output binding to your Visual Studio Code project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-azure-sql-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-azure-sql-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Open the *HttpExample.cs* project file and add the following `ToDoItem` class, which defines the object that is written to the database:

In a C# class library project, you define the bindings as binding attributes on the function method.

Open the *HttpExample.cs* project file and add the following output type class, which defines the combined objects that will be output from our function for both the HTTP response and the SQL output:

```cs
public static class OutputType
{
    [SqlOutput("dbo.ToDo", connectionStringSetting: "SqlConnectionString")]
    public ToDoItem ToDoItem { get; set; }
    public HttpResponseData HttpResponse { get; set; }
}
```

Add a using statement to the `Microsoft.Azure.Functions.Worker.Extensions.Sql` library to the top of the file:

```cs
using Microsoft.Azure.Functions.Worker.Extensions.Sql;
```  
Binding attributes are defined directly in your code. The [Azure SQL output configuration](<../../05_Triggers_and_Bindings/functions_bindings_azure_sql_output.md#configuration>) describes the fields required for an Azure SQL output binding.

For this `MultiResponse` scenario, you need to add an `extraOutputs` output binding to the function.

Add the following properties to the binding configuration:

Binding attributes are defined directly in the *function_app.py* file. You use the `generic_output_binding` decorator to add an [Azure SQL output binding](<../../05_Triggers_and_Bindings/functions_bindings_azure_sql_output.md>):

```python
@app.generic_output_binding(arg_name="toDoItems", type="sql", CommandText="dbo.ToDo", ConnectionStringSetting="SqlConnectionString"
    data_type=DataType.STRING)
```

In this code, `arg_name` identifies the binding parameter referenced in your code, `type` denotes the output binding is a SQL output binding, `CommandText` is the table that the binding writes to, and `ConnectionStringSetting` is the name of an application setting that contains the Azure SQL connection string. The connection string is in the SqlConnectionString setting in the *local.settings.json* file.
