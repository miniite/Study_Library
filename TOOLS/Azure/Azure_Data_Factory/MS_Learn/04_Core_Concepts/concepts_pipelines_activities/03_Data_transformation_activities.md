---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_pipelines_activities/03_Data_transformation_activities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipelines and activities in Azure Data Factory and Azure Synapse Analytics - Data transformation activities

[← Data movement activities](<02_Data_movement_activities.md>) · [Control flow activities →](<04_Control_flow_activities.md>) · section 3/10 of [Pipelines and activities in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how to use pipelines and activities in Azure Data Factory and Azure Synapse Analytics to create data-driven workflows for data movement and processing scenarios.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory and Azure Synapse Analytics support the following transformation activities that can be added either individually or chained with another activity.

For more information, see the [data transformation activities](<../../07_Mapping_Data_Flows_and_Transforms/transform_data/_index.md>) article.

Data transformation activity | Compute environment
---------------------------- | -------------------
[Data Flow](<../../07_Mapping_Data_Flows_and_Transforms/control_flow_execute_data_flow_activity/_index.md>) | Apache Spark clusters managed by Azure Data Factory
[Azure Function](<../../07_Mapping_Data_Flows_and_Transforms/control_flow_azure_function_activity/_index.md>) | Azure Functions
[Hive](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_hadoop_hive.md>) | HDInsight [Hadoop]
[Pig](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_hadoop_pig.md>) | HDInsight [Hadoop]
[MapReduce](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_hadoop_map_reduce.md>) | HDInsight [Hadoop]
[Hadoop Streaming](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_hadoop_streaming.md>) | HDInsight [Hadoop]
[Spark](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_spark.md>) | HDInsight [Hadoop]
[Stored Procedure](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_stored_procedure.md>) | Azure SQL, Azure Synapse Analytics, or SQL Server
[Custom Activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity) | Azure Batch
[Databricks Notebook](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_databricks_notebook.md>) | Azure Databricks
[Databricks Jar Activity](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_databricks_jar.md>) | Azure Databricks
[Databricks Python Activity](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_databricks_python.md>) | Azure Databricks
[Synapse Notebook Activity](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/synapse-notebook-activity) | Azure Synapse Analytics
