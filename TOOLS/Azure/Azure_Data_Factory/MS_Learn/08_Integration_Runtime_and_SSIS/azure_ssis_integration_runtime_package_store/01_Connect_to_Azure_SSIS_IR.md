---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_package_store/01_Connect_to_Azure_SSIS_IR"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-package-store"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage packages with Azure-SSIS Integration Runtime package store - Connect to Azure-SSIS IR

[← overview](<_index.md>) · [Manage folders and packages →](<02_Manage_folders_and_packages.md>) · section 1/5 of [Manage packages with Azure-SSIS Integration Runtime package store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to manage packages with Azure-SSIS Integration Runtime package store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-package-store](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-package-store); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Once your Azure-SSIS IR is provisioned, you can connect to it to browse its package stores on SSMS.

![Connect to Azure-SSIS IR](<../../_media/ssms_package_store_connect_325846.png>)

On the **Object Explorer** window of SSMS, select **Azure-SSIS Integration Runtime** in the **Connect** drop-down menu. Next, sign in to Azure and select the relevant subscription, ADF, and Azure-SSIS IR that you've provisioned with package stores. Your Azure-SSIS IR will appear with **Running Packages** and **Stored Packages** nodes underneath. Expand the **Stored Packages** node to see your package stores underneath. Expand your package stores to see folders and packages underneath. You might be asked to enter the access credentials for your package stores, if SSMS fails to connect to them automatically. For example, if you expand a package store on top of MSDB, you might be asked to connect to your Azure SQL Managed Instance first.

![Connect to Azure SQL Managed Instance](<../../_media/ssms_package_store_connect2_bfbc95.png>)
