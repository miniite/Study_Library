---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/configure_bcdr_azure_ssis_integration_runtime/03_Attach_a_new_Azure_SSIS_IR_to_exis"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/configure-bcdr-azure-ssis-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Azure-SSIS integration runtime for business continuity and disaster recovery (BCDR) - Attach a new Azure-SSIS IR to existing SSISDB hosted by Azure SQL Database/Managed Instance

[← Configure a dual standby Azure-SSIS IR pair with Azure SQL Managed Instance failover group](<02_Configure_a_dual_standby_Azure_SSI.md>) · [overview ↑](<_index.md>) · section 3/3 of [Configure Azure-SSIS integration runtime for business continuity and disaster recovery (BCDR)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - This article describes how to configure Azure-SSIS integration runtime in Azure Data Factory with Azure SQL Database/Managed Instance failover group for business continuity and disaster recovery (BCDR).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/configure-bcdr-azure-ssis-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/configure-bcdr-azure-ssis-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a disaster occurs and impacts your existing Azure-SSIS IR but not Azure SQL Database/Managed Instance in the same region, you can replace it with a new one in another region. To attach your existing SSISDB hosted by Azure SQL Database/Managed Instance to a new Azure-SSIS IR, complete the following steps.

1. If your existing Azure-SSIS IR is still running, you need to stop it first using Azure portal/ADF UI or Azure PowerShell. If the disaster also impacts ADF in the same region, you can skip this step.

1. Using SSMS, run the following command for SSISDB in your Azure SQL Database/Managed Instance to update the metadata that will allow connections from your new ADF/Azure-SSIS IR.

   ```sql
   EXEC [catalog].[failover_integration_runtime] @data_factory_name = 'YourNewADF', @integration_runtime_name = 'YourNewAzureSSISIR'
   ```

1. Using [Azure portal/ADF UI](<../create_azure_ssis_integration_runtime_portal/_index.md>) or [Azure PowerShell](<../create_azure_ssis_integration_runtime_powersh/_index.md>), create your new ADF/Azure-SSIS IR named *YourNewADF*/*YourNewAzureSSISIR*, respectively, in another region. If you use Azure portal/ADF UI, you can ignore the test connection error on **Deployment settings** page of **Integration runtime setup** pane.

## Related content

You can consider these other configuration options for your Azure-SSIS IR:

- [Configure package stores for your Azure-SSIS IR](<../create_azure_ssis_integration_runtime_portal/03_Provision_an_Azure_SSIS_integratio.md#creating-azure-ssis-ir-package-stores>)

- [Configure custom setups for your Azure-SSIS IR](<../how_to_configure_azure_ssis_ir_custom_setup/_index.md>)

- [Configure virtual network injection for your Azure-SSIS IR](<../join_azure_ssis_integration_runtime_virtual_n/_index.md>)

- [Configure self-hosted IR as a proxy for your Azure-SSIS IR](<../self_hosted_integration_runtime_proxy_ssis/_index.md>)
