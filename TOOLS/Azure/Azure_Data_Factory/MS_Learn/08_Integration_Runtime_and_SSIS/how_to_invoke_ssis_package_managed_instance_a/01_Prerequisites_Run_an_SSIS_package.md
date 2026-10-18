---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_managed_instance_a/01_Prerequisites_Run_an_SSIS_package"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-managed-instance-agent"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run SSIS packages by using Azure SQL Managed Instance Agent - Prerequisites + Run an SSIS package in SSISDB

[← overview](<_index.md>) · [Run an SSIS package in the file system →](<02_Run_an_SSIS_package_in_the_file_sy.md>) · section 1/4 of [Run SSIS packages by using Azure SQL Managed Instance Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to run SSIS packages by using Azure SQL Managed Instance Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-managed-instance-agent](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-managed-instance-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

To use this feature, [download](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) and install latest SQL Server Management Studio (SSMS). Version support details as below:

- To run packages in SSISDB or file system, install SSMS version 18.5 or above.
- To run packages in package store, install SSMS version 18.6 or above.

You also need to [provision an Azure-SSIS integration runtime](<../../03_Tutorials/tutorial_deploy_ssis_packages_azure/_index.md>) in Azure Data Factory. It uses a SQL Managed Instance as an endpoint server.

In this procedure, you use SQL Managed Instance Agent to invoke an SSIS package that's stored in SSISDB.

1. In the latest version of SSMS, connect to a SQL Managed Instance.
1. Create a new agent job and a new job step. Under **SQL Server Agent**, right-click the **Jobs** folder, and then select **New Job**.

   ![Selections for creating a new agent job](<../../_media/new_agent_job_b0fa2a.png>)

1. On the **New Job Step** page, select **SQL Server Integration Services Package** as the type.

   ![Selections for creating a new SSIS job step](<../../_media/new_ssis_job_step_3b236f.png>)

1. On the **Package** tab, select **SSIS Catalog** as the package location.
1. Because SSISDB is in a SQL Managed Instance, you don't need to specify authentication.
1. Specify an SSIS package from SSISDB.

   ![Package tab with selections for the package source type](<../../_media/package_source_ssisdb_63e2a0.png>)

1. On the **Configuration** tab, you can:
  
   - Specify parameter values under **Parameters**.
   - Override values under **Connection Managers**.
   - Override the property and choose the logging level under **Advanced**.

   ![Configuration tab with selections for the package source type](<../../_media/package_source_ssisdb_configuration_83f2dd.png>)

1. Select **OK** to save the agent job configuration.
1. Start the agent job to run the SSIS package.
