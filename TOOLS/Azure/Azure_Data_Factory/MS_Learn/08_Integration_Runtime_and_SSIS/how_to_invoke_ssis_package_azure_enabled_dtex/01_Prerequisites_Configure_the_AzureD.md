---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_azure_enabled_dtex/01_Prerequisites_Configure_the_AzureD"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-azure-enabled-dtexec"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run SQL Server Integration Services packages with the Azure-enabled dtexec utility - Prerequisites + Configure the AzureDTExec utility

[← overview](<_index.md>) · [Invoke the AzureDTExec utility →](<02_Invoke_the_AzureDTExec_utility.md>) · section 1/2 of [Run SQL Server Integration Services packages with the Azure-enabled dtexec utility](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to execute SQL Server Integration Services (SSIS) packages with the Azure-enabled dtexec utility.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-azure-enabled-dtexec](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-azure-enabled-dtexec); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

To use AzureDTExec, download and install the latest version of SSMS, which is version 18.3 or later. Download it from [this website](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms).

Installing SSMS on your local machine also installs AzureDTExec. To configure its settings, start SSMS with the **Run as administrator** option. Then select **Tools** > **Migrate to Azure** > **Configure Azure-enabled DTExec**.

![Configure Azure-enabled dtexec menu](<../../_media/ssms_azure_enabled_dtexec_menu_4e02ba.png>)

This action opens a **AzureDTExecConfig** window that needs to be opened with administrative privileges for it to write into the *AzureDTExec.settings* file. If you haven't run SSMS as an administrator, a User Account Control (UAC) window opens. Enter your admin password to elevate your privileges.

![Configure Azure-enabled dtexec settings](<../../_media/ssms_azure_enabled_dtexec_settings_bf7644.png>)

In the **AzureDTExecConfig** window, enter your configuration settings as follows:

- **ApplicationId**: Enter the unique identifier of the Microsoft Entra app that you create with the right permissions to generate pipelines in your data factory. For more information, see [Create a Microsoft Entra app and service principal via Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal).
- **AuthenticationKey**: Enter the authentication key for your Microsoft Entra app.
- **TenantId**: Enter the unique identifier of the Microsoft Entra tenant, under which your Microsoft Entra app is created.
- **DataFactory**: Enter the name of your data factory in which unique pipelines with Execute SSIS Package activity in them are generated based on the values of options provided when you invoke AzureDTExec.
- **IRName**: Enter the name of the Azure-SSIS IR in your data factory, on which the packages specified in their Universal Naming Convention (UNC) path will run when you invoke AzureDTExec.
- **PipelineNameHashStrLen**: Enter the length of hash strings to be generated from the values of options you provide when you invoke AzureDTExec. The strings are used to form unique names for Data Factory pipelines that run your packages on the Azure-SSIS IR. Usually a length of 32 characters is sufficient.
- **ResourceGroup**: Enter the name of the Azure resource group in which your data factory was created.
- **SubscriptionId**: Enter the unique identifier of the Azure subscription, under which your data factory was created.
- **LogAccessDomain**: Enter the domain credential to access your log folder in its UNC path when you write log files, which is required when **LogPath** is specified and **LogLevel** isn't **null**.
- **LogAccessPassword**: Enter the password credential to access your log folder in its UNC path when you write log files, which is required when **LogPath** is specified and **LogLevel** isn't **null**.
- **LogAccessUserName**: Enter the username credential to access your log folder in its UNC path when you write log files, which is required when **LogPath** is specified and **LogLevel** isn't **null**.
- **LogLevel**: Enter the selected scope of logging from predefined **null**, **Basic**, **Verbose**, or **Performance** options for your package executions on the Azure-SSIS IR.
- **LogPath**: Enter the UNC path of the log folder, into which log files from your package executions on the Azure-SSIS IR are written.
- **PackageAccessDomain**: Enter the domain credential to access your packages in their UNC path that's specified when you invoke AzureDTExec.
- **PackageAccessPassword**: Enter the password credential to access your packages in their UNC path that's specified when you invoke AzureDTExec.
- **PackageAccessUserName**: Enter the username credential to access your packages in their UNC path that's specified when you invoke AzureDTExec.

To store your packages and log files in file systems or file shares on-premises, join your Azure-SSIS IR to a virtual network connected to your on-premises network so that it can fetch your packages and write your log files. For more information, see [Join an Azure-SSIS IR to a virtual network](<../join_azure_ssis_integration_runtime_virtual_n/_index.md>).

To avoid showing sensitive values written into the *AzureDTExec.settings* file in plain text, we encode them into strings of Base64 encoding. When you invoke AzureDTExec, all Base64-encoded strings are decoded back into their original values. You can further secure the *AzureDTExec.settings* file by limiting the accounts that can access it.
