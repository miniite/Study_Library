---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/enable_aad_authentication_azure_ssis_ir/03_Provision_Azure_SSIS_IR_with_Power"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Microsoft Entra authentication for Azure-SSIS integration runtime - Provision Azure-SSIS IR with PowerShell

[← Enable Microsoft Entra authentication on Azure SQL Managed Instance](<02_Enable_Microsoft_Entra_authenticat.md>) · [Run SSIS packages using Microsoft Entra authentication with the specified system/user-assigned managed identity for your ADF →](<04_Run_SSIS_packages_using_Microsoft.md>) · section 3/4 of [Enable Microsoft Entra authentication for Azure-SSIS integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This article describes how to enable Microsoft Entra authentication with the specified system/user-assigned managed identity for Azure Data Factory to create Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir](https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To provision your Azure-SSIS IR with PowerShell, do the following things:

1. Install [Azure PowerShell](https://github.com/Azure/azure-powershell/releases/tag/v5.5.0-March2018) module.

2. In your script, don't set `CatalogAdminCredential` parameter. For example:

   ```powershell
   Set-AzDataFactoryV2IntegrationRuntime -ResourceGroupName $ResourceGroupName `
                                         -DataFactoryName $DataFactoryName `
                                         -Name $AzureSSISName `
                                         -Description $AzureSSISDescription `
                                         -Type Managed `
                                         -Location $AzureSSISLocation `
                                         -NodeSize $AzureSSISNodeSize `
                                         -NodeCount $AzureSSISNodeNumber `
                                         -Edition $AzureSSISEdition `
                                         -MaxParallelExecutionsPerNode $AzureSSISMaxParallelExecutionsPerNode `
                                         -CatalogServerEndpoint $SSISDBServerEndpoint `
                                         -CatalogPricingTier $SSISDBPricingTier

   Start-AzDataFactoryV2IntegrationRuntime -ResourceGroupName $ResourceGroupName `
                                           -DataFactoryName $DataFactoryName `
                                           -Name $AzureSSISName
   ```

<a name='run-ssis-packages-using-azure-ad-authentication-with-the-specified-systemuser-assigned-managed-identity-for-your-adf'></a>
