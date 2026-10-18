---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/compute_linked_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute environments supported by Azure Data Factory and Synapse pipelines

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about compute environments that can be used with Azure Data Factory and Synapse Analytics pipelines (such as Azure HDInsight) to transform or process data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

 

This article explains different compute environments that you can use to process or transform data. It also provides details about different configurations (on-demand vs. bring your own) supported when configuring linked services linking these compute environments.

The following table provides a list of supported compute environments and the activities that can run on them. 

| Compute environment                                          | Activities                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [On-demand HDInsight cluster](#azure-hdinsight-on-demand-linked-service) or [your own HDInsight cluster](#azure-hdinsight-linked-service) | [Hive](<../transform_data_using_hadoop_hive.md>), [Pig](<../transform_data_using_hadoop_pig.md>), [Spark](<../transform_data_using_spark.md>), [MapReduce](<../transform_data_using_hadoop_map_reduce.md>), [Hadoop Streaming](<../transform_data_using_hadoop_streaming.md>) |
| [Azure Batch](#azure-batch-linked-service)                   | [Custom](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity)     |
| [ML Studio (classic)](#machine-learning-studio-classic-linked-service) | [ML Studio (classic) activities: Batch Execution and Update Resource](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-machine-learning) |
| [Azure Machine Learning](#azure-machine-learning-linked-service) | [Azure Machine Learning Execute Pipeline](<../transform_data_machine_learning_service.md>) |
| [Azure SQL](#azure-sql-database-linked-service), [Azure Synapse Analytics](#azure-synapse-analytics-linked-service), [SQL Server](#sql-server-linked-service) | [Stored Procedure](<../transform_data_using_stored_procedure.md>) |
| [Azure Databricks](#azure-databricks-linked-service)         | [Notebook](<../transform_data_databricks_notebook.md>), [Jar](<../transform_data_databricks_jar.md>), [Python](<../transform_data_databricks_python.md>) |
| [Azure Synapse Analytics (Artifacts)](#azure-synapse-analytics-artifacts-linked-service) | [Synapse Notebook activity](<../transform_data_synapse_notebook/_index.md>), [Synapse Spark job definition](<../transform_data_synapse_spark_job_definition.md>) |
| [Azure Function](#azure-function-linked-service)         | [Azure Function activity](<../control_flow_azure_function_activity/_index.md>)

>

## Sections (read in order)

1. [HDInsight compute environment](<01_HDInsight_compute_environment.md>)
2. [Azure HDInsight linked service](<02_Azure_HDInsight_linked_service.md>)
3. [Azure Batch linked service](<03_Azure_Batch_linked_service.md>)
4. [Machine Learning Studio (classic) linked service](<04_Machine_Learning_Studio_classic_li.md>)
5. [Azure Machine Learning linked service](<05_Azure_Machine_Learning_linked_serv.md>)
6. [Azure Databricks linked service](<06_Azure_Databricks_linked_service.md>)
7. [Azure Synapse Analytics (Artifacts) linked service](<07_Azure_Synapse_Analytics_Artifacts.md>)
8. [Azure Function linked service](<08_Azure_Function_linked_service.md>)
