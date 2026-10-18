---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_package_store/04_Monitor_Azure_SSIS_IR_and_edit_pac"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-package-store"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage packages with Azure-SSIS Integration Runtime package store - Monitor Azure-SSIS IR and edit package stores

[← Execute packages](<03_Execute_packages.md>) · [Deploying multiple packages with dtutil →](<05_Deploying_multiple_packages_with_d.md>) · section 4/5 of [Manage packages with Azure-SSIS Integration Runtime package store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to manage packages with Azure-SSIS Integration Runtime package store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-package-store](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-package-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you connect to your Azure-SSIS IR on SSMS, you can right-click on it to pop up a menu and select **Go to Azure Data Factory portal** or **Refresh**.

   ![Go to ADF portal](<../../_media/ssms_package_store_monitor2_937b1a.png>)

   *  Select **Go to Azure Data Factory portal** to open the **Integration runtimes** page of ADF monitoring hub, where you can monitor your Azure-SSIS IR. On the **PACKAGE STORES** tile, you can see the number of package stores that are attached to your Azure-SSIS IR.  Selecting that number will pop up a window where you can edit ADF linked services that store the access information for your package stores.

      ![Edit package stores](<../../_media/ssms_package_store_monitor3_a8a59c.png>)

   *  Select **Refresh** to show newly added folders/packages in your package stores and running packages from your package stores.
