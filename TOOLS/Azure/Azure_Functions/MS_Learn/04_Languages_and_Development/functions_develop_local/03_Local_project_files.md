---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_local/03_Local_project_files"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code and test Azure Functions locally - Local project files

[← Local runtime and tools](<02_Local_runtime_and_tools.md>) · [Triggers and bindings →](<04_Triggers_and_bindings.md>) · section 3/7 of [Code and test Azure Functions locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to code and test Azure Functions on your local computer before you run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Functions project directory contains the following files in the project root folder, regardless of language: 

| File name | Description |
| --- | --- |
| host.json | To learn more, see the [host.json reference](<../../11_Reference/functions_host_json/_index.md>). |
| local.settings.json | Settings used by the local Functions runtime, including app settings. To learn more, see [local settings file](#local-settings-file). |
| .gitignore | Prevents the local.settings.json file from being accidentally published to a Git repository. To learn more, see [local settings file](#local-settings-file).|
| .vscode\extensions.json | Settings file used when opening the project folder in Visual Studio Code.  |

Other files in the project depend on your language and specific functions. For more information, see the developer guide for your language.   

### Local settings file

The `local.settings.json` file stores app settings and settings used by local development tools. Use the settings in the `local.settings.json` file only when running your project locally. When you publish your project to Azure, add any required settings to the app settings for the function app.

> **Important**
> Because the `local.settings.json` file might contain secrets, such as connection strings, be cautious about committing it to source control. Tools that support Functions provide ways to synchronize settings in the `local.settings.json` file with the [app settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) in the function app to which your project is deployed.

The `local.settings.json` file has this structure:

```json
{
  "IsEncrypted": false,
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "<language worker>",
    "AzureWebJobsStorage": "<connection-string>",
    "MyBindingConnection": "<binding-connection-string>",
    "AzureWebJobs.HttpExample.Disabled": "true"
  },
  "Host": {
    "LocalHttpPort": 7071,
    "CORS": "*",
    "CORSCredentials": false
  },
  "ConnectionStrings": {
    "SQLConnectionString": "<sqlclient-connection-string>"
  }
}
```

These settings are supported when you run projects locally:

| Setting      | Description                            |
| ------------ | -------------------------------------- |
| **`IsEncrypted`** | When this setting is set to `true`, all values are encrypted by using a local machine key. Used with `func settings` commands. Default value is `false`. You might want to encrypt the local.settings.json file on your local computer when it contains secrets, such as service connection strings. The host automatically decrypts settings when it runs. Use the `func settings decrypt` command before trying to read locally encrypted settings. |
| **`Values`** | Collection of application settings used when a project is running locally. These key-value (string-string) pairs correspond to application settings in your function app in Azure, like [`AzureWebJobsStorage`]. Many triggers and bindings have a property that refers to a connection string app setting, like `Connection` for the [Blob storage trigger](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/05_Configuration.md#configuration>). For these properties, you need an application setting defined in the `Values` array. See the subsequent table for a list of commonly used settings. <br/>Values must be strings and not JSON objects or arrays. Setting names can't include a double underline (`__`) and shouldn't include a colon (`:`). Double underline characters are reserved by the runtime, and the colon is reserved to support [dependency injection](<../functions_dotnet_dependency_injection/05_Working_with_options_and_settings.md#working-with-options-and-settings>). |
| **`Host`** | Settings in this section customize the Functions host process when you run projects locally. These settings are separate from the host.json settings, which also apply when you run projects in Azure. |
| **`LocalHttpPort`** | Sets the default port used when running the local Functions host (`func host start` and `func run`). The `--port` command-line option takes precedence over this setting. For example, when running in Visual Studio IDE, you can change the port number by navigating to the "Project Properties -> Debug" window and explicitly specifying the port number in a `host start --port <your-port-number>` command that can be supplied in the "Application Arguments" field. |
| **`CORS`** | Defines the origins allowed for [cross-origin resource sharing (CORS)](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing). Origins are supplied as a comma-separated list with no spaces. The wildcard value (\*) is supported, which allows requests from any origin. |
| **`CORSCredentials`** |  When set to `true`, allows `withCredentials` requests. |
| **`ConnectionStrings`** | A collection. Don't use this collection for the connection strings used by your function bindings. This collection is used only by frameworks that typically get connection strings from the `ConnectionStrings` section of a configuration file, like [Entity Framework](https://learn.microsoft.com/en-us/ef/ef6/). Connection strings in this object are added to the environment with the provider type of [System.Data.SqlClient](https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient). Items in this collection aren't published to Azure with other app settings. You must explicitly add these values to the `Connection strings` collection of your function app settings. If you're creating a [`SqlConnection`](https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient.sqlconnection) in your function code, store the connection string value with your other connections in **Application Settings** in the portal. |

The following application settings can be included in the **`Values`** array when running locally:

| Setting | Values | Description |
|-----|-----|-----|
|**`AzureWebJobsStorage`**| Storage account connection string, or<br/>`UseDevelopmentStorage=true`| Contains the connection string for an Azure storage account. Required when using triggers other than HTTP. For more information, see the [`AzureWebJobsStorage`] reference.<br/>When you have the [Azurite Emulator](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-use-azurite) installed locally and you set [`AzureWebJobsStorage`] to `UseDevelopmentStorage=true`, the local Functions host uses the emulator. For more information, see [Local storage emulator](#local-storage-emulator).| 
|**`AzureWebJobs.<FUNCTION_NAME>.Disabled`**| `true`\|`false` | To disable a function when running locally, add `"AzureWebJobs.<FUNCTION_NAME>.Disabled": "true"` to the collection, where `<FUNCTION_NAME>` is the name of the function. To learn more, see [How to disable functions in Azure Functions](<../../06_Hosting_Scale_and_Networking/disable_function.md#disable-functions-locally>). |
|**`FUNCTIONS_WORKER_RUNTIME`** | `dotnet`<br/>`dotnet-isolated`<br/>`node`<br/>`java`<br/>`powershell`<br/>`python`| Indicates the targeted language of the Functions runtime. Required for version 2.x and higher of the Functions runtime. The `func init` command generates this setting for your project. To learn more, see the [`FUNCTIONS_WORKER_RUNTIME`](<../../11_Reference/functions_app_settings/_index.md>) reference.|
| **`FUNCTIONS_WORKER_RUNTIME_VERSION`** | `~7` |Indicates to use PowerShell 7 when running locally. If not set, then PowerShell Core 6 is used. This setting is only used when running locally. The PowerShell runtime version is determined by the `powerShellVersion` site configuration setting, when it runs in Azure, which can be [set in the portal](<../functions_reference_powershell/07_PowerShell_versions.md#changing-the-powershell-version>). |

To learn how to use values from the `values` array as environment variables in your function code, see [Environment variables](<../functions_reference_node/21_Environment_variables.md#environment-variables>) in the developer guide.  
To learn how to use values from the `values` array as environment variables in your function code, see [Environment variables](<../functions_reference_java/12_View_logs_and_trace.md#environment-variables>) in the developer guide.  
To learn how to use values from the `values` array as environment variables in your function code, see [Environment variables](<../functions_reference_powershell/09_Environment_variables.md#environment-variables>) in the developer guide.  
To learn how to use values from the `values` array as environment variables in your function code, see [Environment variables](<../functions_reference_python/_index.md>) in the developer guide.

## Synchronize settings

When you develop your functions locally, include any local settings required by your app in the app settings of the function app where you deploy your code. You might also need to download current settings from the function app to your local project. While you can [manually configure app settings in the Azure portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>), the following tools also let you synchronize app settings with local settings in your project:

+ [Visual Studio Code](<../functions_develop_vs_code/12_Application_settings_in_Azure.md#application-settings-in-azure>)
+ [Visual Studio](<../functions_develop_vs/08_Function_app_settings.md#function-app-settings>)
+ [Azure Functions Core Tools](<../functions_run_local/_index.md>)
