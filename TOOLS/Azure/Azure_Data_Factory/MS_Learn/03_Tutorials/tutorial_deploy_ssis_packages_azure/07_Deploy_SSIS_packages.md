---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_packages_azure/07_Deploy_SSIS_packages"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Provision the Azure-SSIS integration runtime in Azure Data Factory - Deploy SSIS packages

[← Provision an Azure-SSIS integration runtime - Connections pane](<06_Provision_an_Azure_SSIS_integratio.md>) · [overview ↑](<_index.md>) · section 7/7 of [Provision the Azure-SSIS integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to provision the Azure-SSIS integration runtime in Azure Data Factory so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you use SSISDB, you can deploy your packages into it and run them on your Azure-SSIS IR by using the Azure-enabled SSDT or SSMS tools. These tools connect to your database server via its server endpoint: 

- For an Azure SQL Database server, the server endpoint format is `<server name>.database.windows.net`.
- For a managed instance with private endpoint, the server endpoint format is `<server name>.<dns prefix>.database.windows.net`.
- For a managed instance with public endpoint, the server endpoint format is `<server name>.public.<dns prefix>.database.windows.net,3342`. 

If you don't use SSISDB, you can deploy your packages into file system, Azure Files, or MSDB hosted by your Azure SQL Managed Instance and run them on your Azure-SSIS IR by using [dtutil](https://learn.microsoft.com/en-us/sql/integration-services/dtutil-utility) and [AzureDTExec](<../../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_azure_enabled_dtex/_index.md>) command-line utilities. 

For more information, see [Deploy SSIS projects/packages](https://learn.microsoft.com/en-us/sql/integration-services/packages/deploy-integration-services-ssis-projects-and-packages).

In both cases, you can also run your deployed packages on Azure-SSIS IR by using the Execute SSIS Package activity in Data Factory pipelines. For more information, see [Invoke SSIS package execution as a first-class Data Factory activity](<../../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_ssis_activity/_index.md>).

See also the following SSIS documentation: 

- [Deploy, run, and monitor SSIS packages in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-deploy-run-monitor-tutorial) 
- [Connect to SSISDB in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-connect-to-catalog-database) 
- [Schedule package executions in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-schedule-packages) 
- [Connect to on-premises data sources with Windows authentication](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-connect-with-windows-auth)

## Related content

To learn about customizing your Azure-SSIS integration runtime, advance to the following article: 

> [!div class="nextstepaction"]
> [Customize an Azure-SSIS IR](<../../08_Integration_Runtime_and_SSIS/how_to_configure_azure_ssis_ir_custom_setup/_index.md>)
