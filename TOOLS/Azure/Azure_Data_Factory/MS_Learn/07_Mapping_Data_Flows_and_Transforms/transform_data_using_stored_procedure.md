---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_stored_procedure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-stored-procedure"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by using the SQL Server Stored Procedure activity in Azure Data Factory or Synapse Analytics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-stored-procedure)

<!-- explainer:start -->
> **From Microsoft Learn** - Explains how to use SQL Server Stored Procedure Activity to invoke a stored procedure in an Azure SQL Database/Data Warehouse from an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-stored-procedure](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-stored-procedure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Stored Procedure activity](https://learn.microsoft.com/en-us/fabric/data-factory/stored-procedure-activity).

You use data transformation activities in a Data Factory or Synapse [pipeline](<../04_Core_Concepts/concepts_pipelines_activities/_index.md>) to transform and process raw data into predictions and insights. The Stored Procedure Activity is one of the transformation activities that pipelines support. This article builds on the [transform data](<transform_data/_index.md>) article, which presents a general overview of data transformation and the supported transformation activities.

> **Note**
> If you are new to Azure Data Factory, read through [Introduction to Azure Data Factory](<../01_Overview_and_Migration/introduction/_index.md>) and do the tutorial: [Tutorial: transform data](<../03_Tutorials/tutorial_transform_data_spark_powershell/_index.md>) before reading this article.  To learn more about Synapse Analytics, read [What is Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is).

You can use the Stored Procedure Activity to invoke a stored procedure in one of the following data stores in your enterprise or on an Azure virtual machine (VM): 

- Azure SQL Database
- Azure Synapse Analytics
- SQL Server Database.  If you are using SQL Server, install Self-hosted integration runtime on the same machine that hosts the database or on a separate machine that has access to the database. Self-Hosted integration runtime is a component that connects data sources on-premises/on Azure VM with cloud services in a secure and managed way. See [Self-hosted integration runtime](<../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>) article for details.

> **Important**
> When copying data into Azure SQL Database or SQL Server, you can configure the **SqlSink** in copy activity to invoke a stored procedure by using the **sqlWriterStoredProcedureName** property. For details about the property, see following connector articles: [Azure SQL Database](<../05_Connectors_and_Data_Movement/connector_azure_sql_database/_index.md>), [SQL Server](<../05_Connectors_and_Data_Movement/connector_sql_server/_index.md>). Invoking a stored procedure while copying data into an Azure Synapse Analytics by using a copy activity is not supported. But, you can use the stored procedure activity to invoke a stored procedure in Azure Synapse Analytics. 
>
> When copying data from Azure SQL Database or SQL Server or Azure Synapse Analytics, you can configure **SqlSource** in copy activity to invoke a stored procedure to read data from the source database by using the **sqlReaderStoredProcedureName** property. For more information, see the following connector articles: [Azure SQL Database](<../05_Connectors_and_Data_Movement/connector_azure_sql_database/_index.md>), [SQL Server](<../05_Connectors_and_Data_Movement/connector_sql_server/_index.md>), [Azure Synapse Analytics](<../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/_index.md>)          

The Stored Procedure activity doesn't support output parameters. To run a stored procedure that returns output parameters or results, use a Lookup or Script activity instead.

If you call a stored procedure with output parameters using stored procedure activity, following error occurs:

`Execution fail against sql server. Please contact SQL Server team if you need further support. Sql error number: 201. Error Message: Procedure or function 'sp_name' expects parameter '@output_param_name', which was not supplied.`

 ## Create a Stored Procedure activity with UI

To use a Stored Procedure activity in a pipeline, complete the following steps:

1. Search for _Stored Procedure_ in the pipeline Activities pane, and drag a Stored Procedure activity to the pipeline canvas.
1. Select the new Stored Procedure activity on the canvas if it is not already selected, and its  **Settings** tab, to edit its details.

   ![Shows the UI for a Stored Procedure activity.](<../_media/stored_procedure_activity_ac3ac1.png>)

1. Select an existing or create a new linked service to an Azure SQL Database, Azure Synapse Analytics, or SQL Server.
1. Choose a stored procedure, and provide any parameters for its execution.

## Syntax details
Here is the JSON format for defining a Stored Procedure Activity:

```json
{
    "name": "Stored Procedure Activity",
    "description":"Description",
    "type": "SqlServerStoredProcedure",
    "linkedServiceName": {
        "referenceName": "AzureSqlLinkedService",
        "type": "LinkedServiceReference"
    },
    "typeProperties": {
        "storedProcedureName": "usp_sample",
        "storedProcedureParameters": {
            "identifier": { "value": "1", "type": "Int" },
            "stringData": { "value": "str1" }

        }
    }
}
```

The following table describes these JSON properties:

| Property                  | Description                              | Required |
| ------------------------- | ---------------------------------------- | -------- |
| name                      | Name of the activity                     | Yes      |
| description               | Text describing what the activity is used for | No       |
| type                      | For Stored Procedure Activity, the activity type is **SqlServerStoredProcedure** | Yes      |
| linkedServiceName         | Reference to the **Azure SQL Database** or **Azure Synapse Analytics** or **SQL Server** registered as a linked service in Data Factory. To learn about this linked service, see [Compute linked services](<compute_linked_services/_index.md>) article. | Yes      |
| storedProcedureName       | Specify the name of the stored procedure to invoke. | Yes      |
| storedProcedureParameters | Specify the values for stored procedure parameters. Use `"param1": { "value": "param1Value","type":"param1Type" }` to pass parameter values and their type supported by the data source. If you need to pass null for a parameter, use `"param1": { "value": null }` (all lower case). | No       |

## Parameter data type mapping
The data type you specify for the parameter is the internal service type that maps to the data type in the data source you are using. You can find the data type mappings for your data source described in the connectors documentation. For example:

- [Azure Synapse Analytics](<../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/14_Data_type_mapping_for_Azure_Synaps.md#data-type-mapping-for-azure-synapse-analytics>)
- [Azure SQL Database data type mapping](<../05_Connectors_and_Data_Movement/connector_azure_sql_database/10_Data_type_mapping_for_Azure_SQL_Da.md#data-type-mapping-for-azure-sql-database>)
- [Oracle  data type mapping](<../05_Connectors_and_Data_Movement/connector_oracle/08_Data_type_mapping_for_Oracle.md#data-type-mapping-for-oracle>)
- [SQL Server data type mapping](<../05_Connectors_and_Data_Movement/connector_sql_server/11_Data_type_mapping_for_SQL_Server.md#data-type-mapping-for-sql-server>)

## Related content
See the following articles that explain how to transform data in other ways: 

* [Hive Activity](<transform_data_using_hadoop_hive.md>)
* [Pig Activity](<transform_data_using_hadoop_pig.md>)
* [MapReduce Activity](<transform_data_using_hadoop_map_reduce.md>)
* [Hadoop Streaming Activity](<transform_data_using_hadoop_streaming.md>)
* [Spark Activity](<transform_data_using_spark.md>)
* [.NET custom activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity)
* [Stored procedure activity](<transform_data_using_stored_procedure.md>)
