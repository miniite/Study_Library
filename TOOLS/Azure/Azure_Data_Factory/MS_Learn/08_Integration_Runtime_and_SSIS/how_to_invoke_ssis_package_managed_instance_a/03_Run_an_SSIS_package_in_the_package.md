---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_managed_instance_a/03_Run_an_SSIS_package_in_the_package"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-managed-instance-agent"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run SSIS packages by using Azure SQL Managed Instance Agent - Run an SSIS package in the package store

[← Run an SSIS package in the file system](<02_Run_an_SSIS_package_in_the_file_sy.md>) · [Cancel SSIS package execution →](<04_Cancel_SSIS_package_execution.md>) · section 3/4 of [Run SSIS packages by using Azure SQL Managed Instance Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to run SSIS packages by using Azure SQL Managed Instance Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-managed-instance-agent](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-managed-instance-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> Package store is not supported in Azure-SSIS IR in Azure Synapse.

In this procedure, you use SQL Managed Instance Agent to run an SSIS package that's stored in the  Azure-SSIS IR package store.

1. In the latest version of SSMS, connect to a SQL Managed Instance.
1. Create a new agent job and a new job step. Under **SQL Server Agent**, right-click the **Jobs** folder, and then select **New Job**.

   ![Selections for creating a new agent job](<../../_media/new_agent_job_b0fa2a.png>)

1. On the **New Job Step** page, select **SQL Server Integration Services Package** as the type.

   ![Selections for creating a new SSIS job step](<../../_media/new_ssis_job_step_3b236f.png>)

1. On the **Package** tab:

   1. For **Package location**, select **Package Store**.

   1. For **Package path**:

      The package path is **`<package store name>\<folder name>\<package name>`**.

      ![Options for package store type](<../../_media/package_source_package_store_39334f.png>)

   1. If your package file is encrypted with a password, select **Encryption password** and enter the password.
1. On the **Configurations** tab, enter the configuration file path if you need a configuration file to run the SSIS package.
   If you store your configuration in Azure Files, its configuration path will be **`\\<storage account name>.file.core.windows.net\<file share name>\<configuration name>.dtsConfig`**.
1. On the **Execution options** tab, you can choose whether to use **Windows authentication** or **32-bit runtime** to run the SSIS package.
1. On the **Logging** tab, you can choose the logging path and corresponding logging access credential to store the log files.
   By default, the logging path is the same as the package folder path, and the logging access credential is the same as the package access credential.
   If you store your logs in Azure Files, your logging path will be **`\\<storage account name>.file.core.windows.net\<file share name>\<log folder name>`**.
1. On the **Set values** tab, you can enter the property path and value to override the package properties.

   For example, to override the value of your user variable, enter its path in the following format: **`\Package.Variables[User::<variable name>].Value`**.
1. Select **OK** to save the agent job configuration.
1. Start the agent job to run the SSIS package.
