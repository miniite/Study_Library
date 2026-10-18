---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_powershell/08_Dependency_management"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions PowerShell developer guide - Dependency management

[← PowerShell versions](<07_PowerShell_versions.md>) · [Environment variables →](<09_Environment_variables.md>) · section 8/12 of [Azure Functions PowerShell developer guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/12)** - Understand how to develop functions by using PowerShell.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managing modules in Azure Functions written in PowerShell can be approached in two ways: using the Managed Dependencies feature or including the modules directly in your app content. Each method has its own advantages, and choosing the right one depends on your specific needs.

### Choosing the right module management approach

**Why use the Managed Dependencies feature?**

- **Simplified initial installation**: Automatically handles module installation based on your `requirements.psd1` file.
- **Auto-upgrades**: Modules are updated automatically, including security fixes, without requiring manual intervention.

**Why include modules in app content?**

- **No dependency on the PowerShell Gallery**: Modules are bundled with your app, eliminating external dependencies.
- **More control**: Avoids the risk of regressions caused by automatic upgrades, giving you full control over which module versions are used.
- **Compatibility**: Works on Flex Consumption and is recommended for other Linux SKUs.

### Managed Dependencies feature

The Managed Dependencies feature allows Azure Functions to automatically download and manage PowerShell modules specified in the `requirements.psd1` file. This feature is enabled by default in new PowerShell function apps.

#### Configuring requirements.psd1

To use Managed Dependencies in Azure Functions with PowerShell, you need to configure a `requirements.psd1` file. This file specifies the modules your function requires, and Azure Functions automatically downloads and updates these modules to ensure that your environment stays up-to-date.

Here's how to set up and configure the `requirements.psd1` file:

1. Create a `requirements.psd1` file in the root directory of your Azure Function if one doesn't already exist.
1. Define the modules and their versions in a PowerShell data structure.

Example `requirements.psd1` file:

```powershell
@{
    'Az' = '9.*'  # Specifies the Az module and will use the latest version with major version 9
}
```

### Including modules in app content

For more control over your module versions and to avoid dependencies on external resources, you can include modules directly in your function app’s content.

To include custom modules:

1. **Create a `Modules` folder** at the root of your function app.

    ```powershell
    mkdir ./Modules
    ```

2. **Copy modules to the `Modules` folder** using one of the following methods:

    - **If modules are already available locally**:

      ```powershell
      Copy-Item -Path /mymodules/mycustommodule -Destination ./Modules -Recurse
      ```

    - **Using `Save-Module` to retrieve from the PowerShell Gallery**:

      ```powershell
      Save-Module -Name MyCustomModule -Path ./Modules
      ```

    - **Using `Save-PSResource` from the `PSResourceGet` module**:

      ```powershell
      Save-PSResource -Name MyCustomModule -Path ./Modules
      ```

Your function app should have the following structure:

```text
PSFunctionApp
 | - MyFunction
 | | - run.ps1
 | | - function.json
 | - Modules
 | | - MyCustomModule
 | | - MyOtherCustomModule
 | | - MySpecialModule.psm1
 | - local.settings.json
 | - host.json
 | - requirements.psd1
```

When you start your function app, the PowerShell language worker adds this `Modules` folder to the `$env:PSModulePath` so that you can rely on module autoloading just as you would in a regular PowerShell script.

> **Note**
> If your function app is under source control, you should confirm that all the content in the Modules folder that you add isn't excluded by .gitignore. For example, if one of your modules has a bin folder that is getting excluded, you would want to modify the .gitignore by replacing `bin` with
>
> ```text
> **/bin/**
> !Modules/**
> ```
>

### Troubleshooting Managed Dependencies

#### Enabling Managed Dependencies

In order for Managed Dependencies to function, the feature must be enabled in host.json:

```json
{
  "managedDependency": {
          "enabled": true
       }
}
```

#### Target specific versions

When targeting specific module versions, it’s important to follow both of the following steps to ensure the correct module version is loaded:

1. **Specify the module version in `requirements.psd1`:**

    ```powershell
    @{
      'Az.Accounts' = '1.9.5'
    }
    ```

1. **Add an import statement to `profile.ps1`:**

    ```powershell
    Import-Module Az.Accounts -RequiredVersion '1.9.5'
    ```

Following these steps ensures the specified version is loaded when your function starts. 

#### Configure specific Managed Dependency interval settings

You can configure how Managed Dependencies are downloaded and installed using the following app settings:

| Setting                     | Default Value             | Description  |
|-----------------------------|---------------------------|--------------|
| **MDMaxBackgroundUpgradePeriod** | `7.00:00:00` (seven days) | Controls the background update period for PowerShell function apps. |
| **MDNewSnapshotCheckPeriod** | `01:00:00` (one hour)     | Specifies how often the PowerShell worker checks for updates. |
| **MDMinBackgroundUpgradePeriod** | `1.00:00:00` (one day)   | Minimum time between upgrade checks. |

#### Dependency management considerations

- **Internet Access**: Managed Dependencies require access to `https://www.powershellgallery.com` to download modules. Ensure that your environment allows this access, including modifying firewall/VNet rules as needed. The required endpoints are described in [Troubleshooting Cmdlets](https://learn.microsoft.com/en-us/powershell/gallery/how-to/getting-support/troubleshooting-cmdlets#required-network-endpoints). These endpoints can be added to the allow list, as required.
- **License Acceptance**: Managed Dependencies doesn't support modules that require license acceptance.
- **Flex Consumption Plan**: The Managed Dependencies feature isn't supported in the Flex Consumption plan. Use custom modules instead.
- **Module Locations**: On your local computer, modules are typically installed in one of the globally available folders in your `$env:PSModulePath`. When running in Azure, the `$env:PSModulePath` for a PowerShell function app differs from `$env:PSModulePath` in a regular PowerShell script and contains both the `Modules` folder uploaded with your app contents and a separate location managed by Managed Dependencies.
