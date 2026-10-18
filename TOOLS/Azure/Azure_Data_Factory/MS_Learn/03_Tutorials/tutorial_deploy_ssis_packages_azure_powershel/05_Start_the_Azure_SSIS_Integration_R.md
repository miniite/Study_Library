---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_packages_azure_powershel/05_Start_the_Azure_SSIS_Integration_R"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up an Azure-SSIS IR in Azure Data Factory by using PowerShell - Start the Azure-SSIS Integration Runtime

[← Create an Azure-SSIS Integration Runtime](<04_Create_an_Azure_SSIS_Integration_R.md>) · [Full script →](<06_Full_script.md>) · section 5/8 of [Set up an Azure-SSIS IR in Azure Data Factory by using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to set up an Azure-SSIS Integration Runtime in Azure Data Factory with PowerShell so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To start the Azure-SSIS IR, run the following commands:

```powershell
write-host("##### Starting #####")
Start-AzDataFactoryV2IntegrationRuntime -ResourceGroupName $ResourceGroupName `
    -DataFactoryName $DataFactoryName `
    -Name $AzureSSISName `
    -Force

write-host("##### Completed #####")
write-host("If any cmdlet is unsuccessful, please consider using -Debug option for diagnostics.")                                  
```

> **Note**
> Excluding any custom setup time, this process should finish within 5 minutes.
>
> If you use SSISDB, the Data Factory service will connect to your database server to prepare SSISDB. 
> 
> When you provision an Azure-SSIS IR, Access Redistributable and Azure Feature Pack for SSIS are also installed. These components provide connectivity to Excel files, Access files, and various Azure data sources, in addition to the data sources that built-in components already support. For more information about built-in/preinstalled components, see [Built-in/preinstalled components on Azure-SSIS IR](<../../08_Integration_Runtime_and_SSIS/built_in_preinstalled_components_ssis_integra/_index.md>). For more information about additional components that you can install, see [Custom setups for Azure-SSIS IR](<../../08_Integration_Runtime_and_SSIS/how_to_configure_azure_ssis_ir_custom_setup/_index.md>).
