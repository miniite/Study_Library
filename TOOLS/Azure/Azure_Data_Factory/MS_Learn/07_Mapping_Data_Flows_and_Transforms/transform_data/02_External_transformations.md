---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data/02_External_transformations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data in Azure Data Factory and Azure Synapse Analytics - External transformations

[← Overview + Transform natively in Azure Data Factory and Azure Synapse Analytics with data flows](<01_Overview_Transform_natively_in_Azu.md>) · [overview ↑](<_index.md>) · section 2/2 of [Transform data in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Transform data or process data in Azure Data Factory or Azure Synapse Analytics using Hadoop, ML Studio (classic), or Azure Data Lake Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data](https://learn.microsoft.com/en-us/azure/data-factory/transform-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Optionally, you can hand-code transformations and manage the external compute environment yourself.

### HDInsight Hive activity
The HDInsight Hive activity in a pipeline executes Hive queries on your own or on-demand Windows/Linux-based HDInsight cluster. See [Hive activity](<../transform_data_using_hadoop_hive.md>) article for details about this activity. 

### HDInsight Pig activity
The HDInsight Pig activity in a pipeline executes Pig queries on your own or on-demand Windows/Linux-based HDInsight cluster. See [Pig activity](<../transform_data_using_hadoop_pig.md>) article for details about this activity. 

### HDInsight MapReduce activity
The HDInsight MapReduce activity in a pipeline executes MapReduce programs on your own or on-demand Windows/Linux-based HDInsight cluster. See [MapReduce activity](<../transform_data_using_hadoop_map_reduce.md>) article for details about this activity.

### HDInsight Streaming activity
The HDInsight Streaming activity in a pipeline executes Hadoop Streaming programs on your own or on-demand Windows/Linux-based HDInsight cluster. See [HDInsight Streaming activity](<../transform_data_using_hadoop_streaming.md>) for details about this activity.

### HDInsight Spark activity
The HDInsight Spark activity in a pipeline executes Spark programs on your own HDInsight cluster. For details, see [Invoke Spark programs with Azure Data Factory or Azure Synapse Analytics](<../transform_data_using_spark.md>). 

### ML Studio (classic) activities

 

The service enables you to easily create pipelines that use a published ML Studio (classic) web service for predictive analytics. Using the [Batch Execution activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-machine-learning) in a pipeline, you can invoke a Studio (classic) web service to make predictions on the data in batch.

Over time, the predictive models in the Studio (classic) scoring experiments need to be retrained using new input datasets. After you are done with retraining, you want to update the scoring web service with the retrained machine learning model. You can use the [Update Resource activity](https://learn.microsoft.com/en-us/azure/data-factory/update-machine-learning-models) to update the web service with the newly trained model.  

See [Use ML Studio (classic) activities](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-machine-learning) for details about these Studio (classic) activities. 

### Stored procedure activity
You can use the SQL Server Stored Procedure activity in a Data Factory pipeline to invoke a stored procedure in one of the following data stores: Azure SQL Database, Azure Synapse Analytics, SQL Server Database in your enterprise or an Azure VM. See [Stored Procedure activity](<../transform_data_using_stored_procedure.md>) article for details.  

### Azure Synapse Notebook activity 

The Azure Synapse Notebook Activity in a Synapse pipeline runs a Synapse notebook in your Azure Synapse workspace. See [Transform data by running an Azure Synapse notebook](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/synapse-notebook-activity).

### Databricks Notebook activity

The Azure Databricks Notebook Activity in a pipeline runs a Databricks notebook in your Azure Databricks workspace. Azure Databricks is a managed platform for running Apache Spark. See [Transform data by running a Databricks notebook](<../transform_data_databricks_notebook.md>).

### Databricks Jar activity

The Azure Databricks Jar Activity in a pipeline runs a Spark Jar in your Azure Databricks cluster. Azure Databricks is a managed platform for running Apache Spark. See [Transform data by running a Jar activity in Azure Databricks](<../transform_data_databricks_jar.md>).

### Databricks Python activity

The Azure Databricks Python Activity in a pipeline runs a Python file in your Azure Databricks cluster. Azure Databricks is a managed platform for running Apache Spark. See [Transform data by running a Python activity in Azure Databricks](<../transform_data_databricks_python.md>).

### Custom activity
If you need to transform data in a way that is not supported by Data Factory, you can create a custom activity with your own data processing logic and use the activity in the pipeline. You can configure the custom .NET activity to run using either an Azure Batch service or an Azure HDInsight cluster. See [Use custom activities](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity) article for details. 

You can create a custom activity to run R scripts on your HDInsight cluster with R installed. See [Run R Script using Azure Data Factory and Synapse pipelines](https://github.com/Azure/Azure-DataFactory/tree/main/SamplesV2). 

### Compute environments
You create a linked service for the compute environment and then use the linked service when defining a transformation activity. There are two supported types of compute environments. 

- **On-Demand**:  In this case, the computing environment is fully managed by the service. It is automatically created by the service before a job is submitted to process data and removed when the job is completed. You can configure and control granular settings of the on-demand compute environment for job execution, cluster management, and bootstrapping actions. 
- **Bring Your Own**: In this case, you can register your own computing environment (for example HDInsight cluster) as a linked service. The computing environment is managed by you and the service uses it to execute the activities. 

See [Compute Linked Services](<../compute_linked_services/_index.md>) article to learn about supported compute services.

## Related content

See the following tutorial for an example of using a transformation activity: [Tutorial: transform data using Spark](<../../03_Tutorials/tutorial_transform_data_spark_powershell/_index.md>)
