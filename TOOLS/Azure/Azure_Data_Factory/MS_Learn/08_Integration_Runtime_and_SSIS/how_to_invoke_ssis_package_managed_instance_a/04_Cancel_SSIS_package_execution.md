---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_managed_instance_a/04_Cancel_SSIS_package_execution"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-managed-instance-agent"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run SSIS packages by using Azure SQL Managed Instance Agent - Cancel SSIS package execution

[← Run an SSIS package in the package store](<03_Run_an_SSIS_package_in_the_package.md>) · [overview ↑](<_index.md>) · section 4/4 of [Run SSIS packages by using Azure SQL Managed Instance Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to run SSIS packages by using Azure SQL Managed Instance Agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-managed-instance-agent](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-managed-instance-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To cancel package execution from a SQL Managed Instance Agent job, take the following steps instead of directly stopping the agent job:

1. Find your SQL agent **jobId** from **msdb.dbo.sysjobs**.
1. Find the corresponding SSIS **executionId** based on the job ID, by using this query:
   ```sql
   select * from '{table for job execution}' where  parameter_value = 'SQL_Agent_Job_{jobId}' order by execution_id desc
   ```
   If your SSIS packages are in SSISDB, then use **ssisdb.internal.execution_parameter_values** as table for job execution. If your SSIS packages are in file system, then use **ssisdb.internal.execution_parameter_values_noncatalog**.
1. Right-click the SSISDB catalog, and then select **Active Operations**.

   ![&quot;Active Operations&quot; on the shortcut menu for the SSISDB catalog](<../../_media/catalog_active_operations_12a55e.png>)

1. Stop the corresponding operation based on **executionId**.

## Related content

You can also schedule SSIS packages by using Azure Data Factory. For step-by-step instructions, see [Azure Data Factory event trigger](<../../06_Control_Flow_Parameters_and_Triggers/how_to_create_event_trigger/_index.md>).
