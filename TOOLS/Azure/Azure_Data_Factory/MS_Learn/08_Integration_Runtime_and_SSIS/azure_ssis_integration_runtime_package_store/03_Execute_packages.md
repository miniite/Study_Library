---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_package_store/03_Execute_packages"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-package-store"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage packages with Azure-SSIS Integration Runtime package store - Execute packages

[← Manage folders and packages](<02_Manage_folders_and_packages.md>) · [Monitor Azure-SSIS IR and edit package stores →](<04_Monitor_Azure_SSIS_IR_and_edit_pac.md>) · section 3/5 of [Manage packages with Azure-SSIS Integration Runtime package store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to manage packages with Azure-SSIS Integration Runtime package store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-package-store](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-package-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you connect to your Azure-SSIS IR on SSMS, you can right-click on any stored packages to pop up a menu and select **Run Package**.  This will open the **Execute Package Utility** dialog, where you can configure your package executions on Azure-SSIS IR as Execute SSIS Package activities in ADF pipelines.

![Execute Package Utility pages 1 & 2](<../../_media/ssms_package_store_execute_b97dd8.png>)

![Execute Package Utility pages 3 & 4](<../../_media/ssms_package_store_execute2_aac97e.png>)

The **General**, **Configurations**, **Execution Options**, and **Logging** pages of **Execute Package Utility** dialog correspond to the  **Settings** tab of Execute SSIS Package activity. On these pages, you can enter the encryption password for your package and access information for your package configuration file. You can also enter your package execution credentials and properties, as well as the access information for your log folder.  The **Set Values** page of **Execute Package Utility** dialog corresponds to the **Property Overrides** tab of Execute SSIS Package activity, where you can enter your existing package properties to override. For more information, see [Run SSIS packages as Execute SSIS Package activities in ADF pipelines](<../how_to_invoke_ssis_package_ssis_activity/_index.md>).

When you select the **Execute** button, a new ADF pipeline with Execute SSIS Package activity will be automatically generated and triggered. If an ADF pipeline with the same settings already exists, it will be rerun and a new pipeline won't be generated. The ADF pipeline and Execute SSIS Package activity will be named `Pipeline_SSMS_YourPackageName_HashString` and `Activity_SSMS_YourPackageName`, respectively.

![Execute Package Utility button](<../../_media/ssms_package_store_execute3_f5b39b.png>)

![Execute SSIS Package activity](<../../_media/ssis_activity_package_store_82c69a.png>)

## Monitor and stop running packages

After you connect to your Azure-SSIS IR on SSMS, you can expand the **Running Packages** node to see your currently running packages underneath.  Right-click on any of them to pop up a menu and select **Stop** or **Refresh**.

   ![Monitor and stop running packages](<../../_media/ssms_package_store_monitor_4a3756.png>)

   *  Select **Stop** to cancel the currently running ADF pipeline that runs the package as Execute SSIS Package activity.

   *  Select **Refresh** to show newly running packages from your package stores.
