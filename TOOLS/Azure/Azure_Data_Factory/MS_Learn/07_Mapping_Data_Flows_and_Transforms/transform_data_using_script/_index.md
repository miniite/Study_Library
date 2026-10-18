---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_script"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by using the Script activity in Azure Data Factory or Synapse Analytics

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script)

<!-- explainer:start -->
> **From Microsoft Learn** - Explains how to use the Script Activity to transform data in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-script); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Script activity](https://learn.microsoft.com/en-us/fabric/data-factory/script-activity).

You use data transformation activities in a Data Factory or Synapse [pipeline](<../../04_Core_Concepts/concepts_pipelines_activities/_index.md>) to transform and process raw data into predictions and insights. The Script activity is one of the transformation activities that pipelines support. This article builds on the [transform data article](<../transform_data/_index.md>), which presents a general overview of data transformation and the supported transformation activities. 

Using the script activity, you can execute common operations with Data Manipulation Language (DML), and Data Definition Language (DDL). DML statements like INSERT, UPDATE, DELETE and SELECT let users insert, modify, delete, and retrieve data in the database. DDL statements like CREATE, ALTER and DROP allow a database manager to create, modify, and remove database objects such as tables, indexes, and users.

You can use the Script activity to invoke a SQL script in one of the following data stores in your enterprise or on an Azure virtual machine (VM): 

- Azure Database for PostgreSQL (Version 2.0)
- Azure SQL Database 
- Azure Synapse Analytics
- SQL Server Database. If you're using SQL Server, install Self-hosted integration runtime on the same machine that hosts the database or on a separate machine that has access to the database. Self-Hosted integration runtime is a component that connects data sources on-premises/on Azure VM with cloud services in a secure and managed way. See the [Self-hosted integration runtime](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>) article for details.
- Oracle
- Snowflake

The script can contain either a single SQL statement or multiple SQL statements that run sequentially. You can use the Script task for the following purposes:

- Truncate a table in preparation for inserting data. 
- Create, alter, and drop database objects such as tables and views. 
- Re-create fact and dimension tables before loading data into them. 
- Run stored procedures. If the SQL statement invokes a stored procedure that returns results from a temporary table, use the WITH RESULT SETS option to define metadata for the result set. 
- Save the rowset returned from a query as activity output for downstream consumption.

## Sections (read in order)

1. [Syntax details](<01_Syntax_details.md>)
2. [Activity output](<02_Activity_output.md>)
3. [Configure the Script activity using UI](<03_Configure_the_Script_activity_usin.md>)
