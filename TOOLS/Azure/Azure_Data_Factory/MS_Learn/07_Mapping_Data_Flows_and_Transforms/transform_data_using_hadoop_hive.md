---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_hadoop_hive"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-hadoop-hive"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data using Hadoop Hive activity in Azure Data Factory or Synapse Analytics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-hadoop-hive)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how you can use the Hive Activity in an Azure Data Factory or Synapse Analytics pipeline to run Hive queries on an on-demand/your own HDInsight cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-hadoop-hive](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-hadoop-hive); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Azure HDInsight activity](https://learn.microsoft.com/en-us/fabric/data-factory/azure-hdinsight-activity).

The HDInsight Hive activity in an Azure Data Factory or Synapse Analytics [pipeline](<../04_Core_Concepts/concepts_pipelines_activities/_index.md>) executes Hive queries on [your own](<compute_linked_services/02_Azure_HDInsight_linked_service.md#azure-hdinsight-linked-service>) or [on-demand](<compute_linked_services/01_HDInsight_compute_environment.md#azure-hdinsight-on-demand-linked-service>)  HDInsight cluster. This article builds on the [data transformation activities](<transform_data/_index.md>) article, which presents a general overview of data transformation and the supported transformation activities.

If you are new to Azure Data Factory and Synapse Analytics, read through the introduction articles for [Azure Data Factory](<../01_Overview_and_Migration/introduction/_index.md>) or [Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is), and do the [Tutorial: transform data](<../03_Tutorials/tutorial_transform_data_spark_powershell/_index.md>) before reading this article. 

## Add an HDInsight Hive activity to a pipeline with UI

To use an HDInsight Hive activity for Azure Data Lake Analytics in a pipeline, complete the following steps:

1. Search for _Hive_ in the pipeline Activities pane, and drag a Hive activity to the pipeline canvas.
1. Select the new Hive activity on the canvas if it is not already selected.
1. Select the  **HDI Cluster** tab to select or create a new linked service to an HDInsight cluster that will be used to execute the Hive activity.

   ![Shows the UI for a Hive activity.](<../_media/hive_activity_0b917b.png>)

1. Select the **Script** tab to select or create a new storage linked service, and a path within the storage location, which will host the script.

   ![Shows the UI for the Script tab for a Hive activity.](<../_media/hive_script_configuration_a85cb0.png>)

## Syntax

```json
{
    "name": "Hive Activity",
    "description": "description",
    "type": "HDInsightHive",
    "linkedServiceName": {
        "referenceName": "MyHDInsightLinkedService",
        "type": "LinkedServiceReference"
    },
    "typeProperties": {
        "scriptLinkedService": {
            "referenceName": "MyAzureStorageLinkedService",
            "type": "LinkedServiceReference"
        },
        "scriptPath": "MyAzureStorage\\HiveScripts\\MyHiveScript.hql",
        "getDebugInfo": "Failure",
        "arguments": [
            "SampleHadoopJobArgument1"
        ],
        "defines": {
            "param1": "param1Value"
        }
    }
}
```
## Syntax details
| Property            | Description                                                  | Required |
| ------------------- | ------------------------------------------------------------ | -------- |
| name                | Name of the activity                                         | Yes      |
| description         | Text describing what the activity is used for                | No       |
| type                | For Hive Activity, the activity type is HDinsightHive        | Yes      |
| linkedServiceName   | Reference to the HDInsight cluster registered as a linked service. To learn about this linked service, see [Compute linked services](<compute_linked_services/_index.md>) article. | Yes      |
| scriptLinkedService | Reference to an Azure Storage Linked Service used to store the Hive script to be executed. Only **[Azure Blob Storage](<../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>)** and **[ADLS Gen2](<../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>)** linked services are supported here. If you don't specify this Linked Service, the Azure Storage Linked Service defined in the HDInsight Linked Service is used.  | No       |
| scriptPath          | Provide the path to the script file stored in the Azure Storage referred by scriptLinkedService. The file name is case-sensitive. | Yes      |
| getDebugInfo        | Specifies when the log files are copied to the Azure Storage used by HDInsight cluster (or) specified by scriptLinkedService. Allowed values: None, Always, or Failure. Default value: None. | No       |
| arguments           | Specifies an array of arguments for a Hadoop job. The arguments are passed as command-line arguments to each task. | No       |
| defines             | Specify parameters as key/value pairs for referencing within the Hive script. | No       |
| queryTimeout        | Query timeout value (in minutes). Applicable when the HDInsight cluster is with Enterprise Security Package enabled. | No       |

>**Note**
>The default value for queryTimeout is 120 minutes. 

## Related content
See the following articles that explain how to transform data in other ways: 

* [Pig activity](<transform_data_using_hadoop_pig.md>)
* [MapReduce activity](<transform_data_using_hadoop_map_reduce.md>)
* [Hadoop Streaming activity](<transform_data_using_hadoop_streaming.md>)
* [Spark activity](<transform_data_using_spark.md>)
* [.NET custom activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity)
* [Stored procedure activity](<transform_data_using_stored_procedure.md>)
