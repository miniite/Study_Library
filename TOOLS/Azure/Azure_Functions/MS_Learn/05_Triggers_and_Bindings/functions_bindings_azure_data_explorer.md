---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_data_explorer"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-data-explorer"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Explorer bindings for Azure Functions overview (preview)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-data-explorer)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure Data Explorer bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-data-explorer](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-data-explorer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This set of articles explains how to work with [Azure Data Explorer](https://learn.microsoft.com/en-us/azure/data-explorer/index) bindings in Azure Functions. Azure Functions supports input bindings and output bindings for Azure Data Explorer clusters.

| Action | Type |
|---------|---------|
| Read data from a database | [Input binding](<functions_bindings_azure_data_explorer_input/_index.md>) |
| Ingest data to a database | [Output binding](<functions_bindings_azure_data_explorer_output/_index.md>) |

## Install the extension

The extension NuGet package you install depends on the C# mode you're using in your function app.

**Isolated worker model**

Functions run in an isolated C# worker process. To learn more, see [Guide for running C# Azure Functions in an isolated worker process](<../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>).

Add the extension to your project by installing [this NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Kusto/).

```bash
dotnet add package Microsoft.Azure.Functions.Worker.Extensions.Kusto --prerelease
```

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

Functions run in the same process as the Functions host. To learn more, see [Develop C# class library functions using Azure Functions](<../04_Languages_and_Development/functions_dotnet_class_library/_index.md>).

Add the extension to your project by installing [this NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.Kusto).

```bash
dotnet add package Microsoft.Azure.WebJobs.Extensions.Kusto --prerelease
```

---

## Install the bundle

Azure Data Explorer bindings extension is part of a preview [extension bundle], which is specified in your *host.json* project file.

**Preview Bundle v4.x**

You can add the preview extension bundle by adding or replacing the following code in your *host.json* file:

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle.Preview",
    "version": "[4.*, 5.0.0)"
  }
}
```

**Preview Bundle v3.x**

Azure Data Explorer bindings for Azure Functions aren't available for the v3 version of the Functions runtime.

---

## Functions runtime

> **Note**
> Python language support for the Azure Data Explorer bindings extension is available starting with v4.6.0 or later of the [Functions runtime](<../06_Hosting_Scale_and_Networking/set_runtime_version/_index.md>). You might need to update your installation of Azure Functions [Core Tools](<../04_Languages_and_Development/functions_run_local/_index.md>) for local development.

## Install the bundle

The Azure Data Explorer bindings extension is part of a preview [extension bundle], which is specified in your *host.json* project file.

**Preview Bundle v4.x**

You can add the preview extension bundle by adding or replacing the following code in your *host.json* file:

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle.Preview",
    "version": "[4.*, 5.0.0)"
  }
}
```

**Preview Bundle v3.x**

Azure Data Explorer bindings for Azure Functions aren't available for the v3 version of the Functions runtime.

---

## Install the bundle

Azure Data Explorer bindings extension is part of a preview [extension bundle], which is specified in your *host.json* project file.

**Preview Bundle v4.x**

You can add the preview extension bundle by adding or replacing the following code in your *host.json* file:

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle.Preview",
    "version": "[4.*, 5.0.0)"
  }
}
```

**Preview Bundle v3.x**

Azure Data Explorer bindings for Azure Functions aren't available for the v3 version of the Functions runtime.

---

## Update packages

Add the Java library for Azure Data Explorer bindings to your Functions project with an update to the `pom.xml` file in your Python Azure Functions project, as follows:

```xml
<dependency>
    <groupId>com.microsoft.azure.functions</groupId>
    <artifactId>azure-functions-java-library-kusto</artifactId>
    <version>1.0.4-Preview</version>
</dependency>
```

## Kusto connection string

Azure Data Explorer bindings for Azure Functions have a required property for the connection string on all bindings. The connection string is documented at [Kusto connection strings](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/api/connection-strings/kusto).

## Considerations

- Azure Data Explorer binding supports version 4.x and later of the Functions runtime.
- Source code for the Azure Data Explorer bindings is in [this GitHub repository](https://github.com/Azure/Webjobs.Extensions.Kusto).
- For enhanced security, your function app should use managed identities when connecting to Azure Data Explorer instead of using connection strings that contain keys. For more information, see [Kusto connection strings](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/api/connection-strings/kusto). For managed identity-based connections, you must set the `managedServiceIdentity` property in the binding definition. 
- This binding requires connectivity to Azure Data Explorer. For input bindings, users require **Viewer** permissions. For output bindings, users require **Ingestor** permissions. For more information about permissions, see [Role-based access control](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/management/access-control/role-based-access-control). 

## Next steps

- [Read data from a database (input binding)](<functions_bindings_azure_data_explorer_input/_index.md>)
- [Save data to a database (output binding)](<functions_bindings_azure_data_explorer_output/_index.md>)

[extension bundle]: extension-bundles.md
