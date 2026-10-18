---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_cosmos_db_vs_cod/04_Add_an_output_binding"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Cosmos DB using Visual Studio Code - Add an output binding

[← Register binding extensions](<03_Register_binding_extensions.md>) · [Add code that uses the output binding →](<05_Add_code_that_uses_the_output_bind.md>) · section 4/9 of [Connect Azure Functions to Azure Cosmos DB using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn how to connect Azure Functions to an Azure Cosmos DB account by adding an output binding to your Visual Studio Code project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In a C# class library project, the bindings are defined as binding attributes on the function method. 

Open the *HttpExample.cs* project file and add the following classes:

The `MyDocument` class defines an object that gets written to the database. The connection string for the Storage account is set by the `Connection` property. In this case, you could omit `Connection` because you're already using the default storage account.

The `MultiResponse` class allows you to both write to the specified collection in the Azure Cosmos DB and return an HTTP success message. Because you need to return a `MultiResponse` object, you need to also update the method signature.

Specific attributes specify the name of the container and the name of its parent database. The connection string for your Azure Cosmos DB account is set by the `CosmosDbConnectionString`.  
Binding attributes are defined directly in your function code. The [Azure Cosmos DB output configuration](<../../05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_output/11_Configuration.md#configuration>) describes the fields required for an Azure Cosmos DB output binding.  

For this `MultiResponse` scenario, you need to add an `extraOutputs` output binding to the function.

Add the following properties to the binding configuration:

Binding attributes are defined directly in the *function_app.py* file. You use the `cosmos_db_output` decorator to add an [Azure Cosmos DB output binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-triggers-python#azure-cosmos-db-output-binding):

```python
@app.cosmos_db_output(arg_name="outputDocument", database_name="my-database", 
    container_name="my-container", connection="CosmosDbConnectionString")
```

In this code, `arg_name` identifies the binding parameter referenced in your code, `database_name` and `container_name` are the database and collection names that the binding writes to, and `connection` is the name of an application setting that contains the connection string for the Azure Cosmos DB account, which is in the `CosmosDbConnectionString` setting in the *local.settings.json* file.
