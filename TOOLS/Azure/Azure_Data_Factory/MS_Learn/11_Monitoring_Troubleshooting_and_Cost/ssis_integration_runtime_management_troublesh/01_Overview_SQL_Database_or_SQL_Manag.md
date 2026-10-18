---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/ssis_integration_runtime_management_troublesh/01_Overview_SQL_Database_or_SQL_Manag"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-management-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot SSIS Integration Runtime management - Overview + SQL Database or SQL Managed Instance issues

[← overview](<_index.md>) · [Custom setup issues →](<02_Custom_setup_issues.md>) · section 1/4 of [Troubleshoot SSIS Integration Runtime management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - This article provides troubleshooting guidance for management issues of SSIS Integration Runtime (SSIS IR)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-management-troubleshoot](https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-management-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Overview

If you run into any issue while provisioning or deprovisioning SSIS IR, you see an error message in the Microsoft Azure Data Factory portal or an error returned from a PowerShell cmdlet. The error always appears in the format of an error code with a detailed error message.

If the error code is InternalServerError, the service has transient issues, and you should retry the operation later. If a retry doesn’t help, contact the Azure Data Factory support team.

Otherwise, three major external dependencies can cause errors: Azure SQL Database or Azure SQL Managed Instance, a custom setup script, and a virtual network configuration.

SQL Database or SQL Managed Instance is required if you're provisioning SSIS IR with an SSIS catalog database. The SSIS IR must be able to access SQL Database or SQL Managed Instance. Also, the sign-in account for SQL Database or SQL Managed Instance must have permission to create an SSIS catalog database (SSISDB). If there's an error, an error code with a detailed SQL exception message will be shown in the Data Factory portal. Use the information in the following list to troubleshoot the error codes.

### AzureSqlConnectionFailure

You might see this issue when you're provisioning a new SSIS IR or while IR is running. If you experience this error during IR provisioning, you might get a detailed SqlException message in the error message that indicates one of the following problems:

* A network connection issue. Check whether the host name for SQL Database or SQL Managed Instance  is accessible. Also verify that no firewall or network security group (NSG) is blocking SSIS IR access to the server.
* Sign in failed during SQL authentication. The account provided can't sign in to the SQL Server database. Make sure you provide the correct user account.
* Sign in failed during Microsoft Entra ID
 authentication (managed identity). Add the managed identity of your factory to a Microsoft Entra group, and make sure the managed identity has access permissions to your catalog database server.
* Connection timeout. This error is always caused by a security-related configuration. We recommend that you:
  1. Create a new VM.
  1. Join the VM to the same Microsoft Azure Virtual Network of IR if IR is in a virtual network.
  1. Install SSMS and check the SQL Database or SQL Managed Instance status.

For other problems, fix the issue shown in the detailed SQL Exception error message. If you’re still having problems, contact the SQL Database or SQL Managed Instance support team.

If you see the error when IR is running, network security group or firewall changes are likely preventing the SSIS IR worker node from accessing SQL Database or SQL Managed Instance. Unblock the SSIS IR worker node so that it can access SQL Database or SQL Managed Instance.

### CatalogCapacityLimitError

Here's what this kind of error message might look like: “The database 'SSISDB' has reached its size quota. Partition or delete data, drop indexes, or consult the documentation for possible resolutions.” 

The possible solutions are:
* Increase the quota size of your SSISDB.
* Change the configuration of SSISDB to reduce the size by:
   * Reducing the retention period and number of project versions.
   * Reducing the retention period of the log.
   * Changing the default level of the log.

### CatalogDbBelongsToAnotherIR

This error means SQL Database or SQL Managed Instance already has an SSISDB and that it's being used by another IR. You need to either provide a different SQL Database or SQL Managed Instance or else delete the existing SSISDB and restart the new IR.

### CatalogDbCreationFailure

This error can occur for one of the following reasons:

* The user account that's configured for the SSIS IR doesn't have permission to create the database. You can grant the user permission to create the database.
* A timeout occurs during database creation, such as an execution timeout or a DB operation timeout. You should retry the operation later. If the retry doesn’t work, contact the SQL Database or SQL Managed Instance support team.

For other issues, check the SQL Exception error message and fix the issue mentioned in the error details. If you’re still having problems, contact the SQL Database or SQL Managed Instance support team.

### InvalidCatalogDb

This kind of error message looks like this: “Invalid object name 'catalog.catalog_properties'.” In this situation, either you already have a database named SSISDB but it wasn't created by SSIS IR, or the database is in an invalid state that's caused by errors in the last SSIS IR provisioning. You can drop the existing database with the name SSISDB, or you can configure a new SQL Database or SQL Managed Instance for the IR.
