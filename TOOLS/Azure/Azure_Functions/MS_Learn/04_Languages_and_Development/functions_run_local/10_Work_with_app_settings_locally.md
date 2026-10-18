---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/10_Work_with_app_settings_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Work with app settings locally

[← Deploy containers](<09_Deploy_containers.md>) · [Configure binding extensions →](<11_Configure_binding_extensions.md>) · section 10/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When your function app runs in Azure, settings required by your functions are [stored encrypted in app settings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-how-to-use-azure-function-app-settings#settings). During local development, these settings are instead added to the `Values` collection in the *local.settings.json* file. The *local.settings.json* file also stores settings used by local development tools. 

Items in the `Values` collection in your project's *local.settings.json* file are intended to mirror items in your function app's [application settings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-how-to-use-azure-function-app-settings#settings) in Azure.

The following considerations apply when working with the local settings file:

+ Because the *local.settings.json* may contain secrets, such as connection strings, you should never store it in a remote repository. Core Tools helps you encrypt this local settings file for improved security. For more information, see [Local settings file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>). You can also [encrypt the local.settings.json file](#encrypt-the-local-settings-file) for added security. 

+ By default, local settings aren't migrated automatically when the project is published to Azure. Use the [`--publish-local-settings`][func azure functionapp publish] option when you publish your project files to make sure these settings are added to the function app in Azure. Values in the `ConnectionStrings` section are never published. You can also [upload settings from the *local.settings.json* file](#upload-local-settings-to-azure) at any time. 

+ You can download and overwrite settings in your local.settings.json file with settings from your function app in Azure. For more information, see [Download application settings](#download-application-settings).   
+ The function app settings values can also be read in your code as environment variables. For more information, see [Environment variables](<../functions_dotnet_class_library/13_Environment_variables.md#environment-variables>).
+ The function app settings values can also be read in your code as environment variables. For more information, see [Environment variables](<../functions_reference_java/12_View_logs_and_trace.md#environment-variables>).
+ The function app settings values can also be read in your code as environment variables. For more information, see [Environment variables](<../functions_reference_node/21_Environment_variables.md#environment-variables>).
+ The function app settings values can also be read in your code as environment variables. For more information, see [Environment variables](<../functions_reference_powershell/09_Environment_variables.md#environment-variables>).
+ The function app settings values can also be read in your code as environment variables. For more information, see [Environment variables](<../functions_reference_python/_index.md>).

+ When no valid storage connection string is set for [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>) and a local storage emulator isn't being used, an error is shown. You can use Core Tools to [download a specific connection string](#download-a-storage-connection-string) from any of your Azure Storage accounts.

### Download application settings

From the project root, use the following command to download all application settings from the `myfunctionapp12345` app in Azure:

```console
func azure functionapp fetch-app-settings myfunctionapp12345
```

This command overwrites any existing settings in the *local.settings.json* file with values from Azure. When not already present, new items are added to the collection. For more information, see the [`func azure functionapp fetch-app-settings`](<../../11_Reference/functions_core_tools_reference/11_func_azure_functionapp.md#func-azure-functionapp-fetch-app-settings>) command.

### Download a storage connection string

Core Tools also make it easy to get the connection string of any storage account to which you have access. From the project root, use the following command to download the connection string from a storage account named `mystorage12345`.   

```console
func azure storage fetch-connection-string mystorage12345
```

This command adds a setting named `mystorage12345_STORAGE` to the *local.settings.json* file, which contains the connection string for the `mystorage12345` account. For more information, see the [`func azure storage fetch-connection-string`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-storage-fetch-connection-string>) command. 

For improved security during development, consider [encrypting the *local.settings.json* file](#encrypt-the-local-settings-file). 

### Upload local settings to Azure

When you publish your project files to Azure without using the `--publish-local-settings` option, settings in the *local.settings.json* file aren't set in your function app. You can always rerun the `func azure functionapp publish` with the `--publish-settings-only` option to upload just the settings without republishing the project files. 

The following example uploads only settings from the `Values` collection in the *local.settings.json* file to the function app in Azure named `myfunctionapp12345`:

```console
func azure functionapp publish myfunctionapp12345 --publish-settings-only
```

### Encrypt the local settings file

To improve security of connection strings and other valuable data in your local settings, Core Tools lets you encrypt the *local.settings.json* file. When this file is encrypted, the runtime automatically decrypts the settings when needed the same way it does with application setting in Azure. You can also decrypt a locally encrypted file to work with the settings.

Use the following command to encrypt the local settings file for the project:

```console
func settings encrypt
```

Use the following command to decrypt an encrypted local setting, so that you can work with it:

```console
func settings decrypt
``` 

When the settings file is encrypted and decrypted, the file's `IsEncrypted` setting also gets updated.
