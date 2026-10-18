---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_azure_ssis_integration_runtime_deploy"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-deploy-packages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy SSIS packages

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-deploy-packages)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to deploy and run SSIS packages in Azure Data Factory with the Azure-SSIS integrated runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-deploy-packages](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-deploy-packages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After configuration of your Azure-SSIS integration runtime, you can deploy and run packages in Azure directly.

## Using SSISDB

If you use SSISDB, you can deploy your packages into it and run them on your Azure-SSIS IR by using the Azure-enabled SSDT or SSMS tools. These tools connect to your database server via its server endpoint: 

- For an Azure SQL Database server, the server endpoint format is `<server name>.database.windows.net`.
- For a managed instance with private endpoint, the server endpoint format is `<server name>.<dns prefix>.database.windows.net`.
- For a managed instance with public endpoint, the server endpoint format is `<server name>.public.<dns prefix>.database.windows.net,3342`. 

## Using file system, Azure files, or MSDB

If you don't use SSISDB, you can deploy your packages into file system, Azure Files, or MSDB hosted by your Azure SQL Managed Instance and run them on your Azure-SSIS IR by using [dtutil](https://learn.microsoft.com/en-us/sql/integration-services/dtutil-utility) and [AzureDTExec](<how_to_invoke_ssis_package_azure_enabled_dtex/_index.md>) command-line utilities. 

For more information, see [Deploy SSIS projects/packages](https://learn.microsoft.com/en-us/sql/integration-services/packages/deploy-integration-services-ssis-projects-and-packages).

In both cases, you can also run your deployed packages on Azure-SSIS IR by using the Execute SSIS Package activity in Data Factory pipelines. For more information, see [Invoke SSIS package execution as a first-class Data Factory activity](<how_to_invoke_ssis_package_ssis_activity/_index.md>).

## Related content

- [Learn how to provision an Azure-SSIS IR using the Azure portal](<create_azure_ssis_integration_runtime_portal/_index.md>).
- [Learn how to provision an Azure-SSIS IR using Azure PowerShell](<create_azure_ssis_integration_runtime_powersh/_index.md>).
- [Learn how to provision an Azure-SSIS IR using an Azure Resource Manager template](<create_azure_ssis_integration_runtime_resourc.md>).

See other Azure-SSIS IR topics in this documentation:

- [Azure-SSIS integration runtime](<concepts_integration_runtime/04_Azure_SSIS_integration_runtime.md#azure-ssis-integration-runtime>). This article provides information about integration runtimes in general, including Azure-SSIS IR.
- [Monitor an Azure-SSIS IR](<../11_Monitoring_Troubleshooting_and_Cost/monitor_integration_runtime/03_Azure_SSIS_integration_runtime.md#azure-ssis-integration-runtime>). This article shows you how to retrieve and understand information about your Azure-SSIS IR.
- [Manage an Azure-SSIS IR](<../11_Monitoring_Troubleshooting_and_Cost/manage_azure_ssis_integration_runtime.md>). This article shows you how to stop, start, or delete your Azure-SSIS IR. It also shows you how to scale out your Azure-SSIS IR by adding more nodes.
- [Deploy, run, and monitor SSIS packages in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-deploy-run-monitor-tutorial)   
- [Connect to SSISDB in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-connect-to-catalog-database)
- [Connect to on-premises data sources with Windows authentication](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-connect-with-windows-auth) 
- [Schedule package executions in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-schedule-packages)
