---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_hadoop_pig"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-hadoop-pig"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data using Hadoop Pig activity in Azure Data Factory or Synapse Analytics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-hadoop-pig)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how you can use the Pig Activity to run Pig scripts on an on-demand/your own HDInsight cluster with Azure Data Factory or Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-hadoop-pig](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-hadoop-pig); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Azure HDInsight activity](https://learn.microsoft.com/en-us/fabric/data-factory/azure-hdinsight-activity).

The HDInsight Pig activity in a Data Factory [pipeline](<../04_Core_Concepts/concepts_pipelines_activities/_index.md>) executes Pig queries on [your own](<compute_linked_services/02_Azure_HDInsight_linked_service.md#azure-hdinsight-linked-service>) or [on-demand](<compute_linked_services/01_HDInsight_compute_environment.md#azure-hdinsight-on-demand-linked-service>) HDInsight cluster. This article builds on the [data transformation activities](<transform_data/_index.md>) article, which presents a general overview of data transformation and the supported transformation activities.

To learn more, read through the introduction to [Azure Data Factory](<../01_Overview_and_Migration/introduction/_index.md>) or [Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is) and do the [Tutorial: transform data](<../03_Tutorials/tutorial_transform_data_spark_powershell/_index.md>) before reading this article. 

## Add an HDInsight Pig activity to a pipeline with UI

To use an HDInsight Pig activity to a pipeline, complete the following steps:

1. Search for _Pig_ in the pipeline Activities pane, and drag a Pig activity to the pipeline canvas.
1. Select the new Pig activity on the canvas if it is not already selected.
1. Select the  **HDI Cluster** tab to select or create a new linked service to an HDInsight cluster that will be used to execute the MapReduce activity.

   ![Shows the UI for a Pig activity.](<../_media/pig_activity_db7024.png>)

1. Select the **Script** tab to select or create a new script linked service to an Azure Storage location where your script will be hosted.  Specify a class name to be executed there, and a file path within the storage location.  You can also configure advanced details including debugging configuration, and arguments and parameters to be passed to the script.

   ![Shows the UI for the Script tab for a Pig activity.](<../_media/pig_script_configuration_d28c9f.png>)

## Syntax

```json
{
    "name": "Pig Activity",
    "description": "description",
    "type": "HDInsightPig",
    "linkedServiceName": {
        "referenceName": "MyHDInsightLinkedService",
        "type": "LinkedServiceReference"
    },
    "typeProperties": {
        "scriptLinkedService": {
            "referenceName": "MyAzureStorageLinkedService",
            "type": "LinkedServiceReference"
        },
        "scriptPath": "MyAzureStorage\\PigScripts\\MyPigScript.pig",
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

| Property            | Description                              | Required |
| ------------------- | ---------------------------------------- | -------- |
| name                | Name of the activity                     | Yes      |
| description         | Text describing what the activity is used for | No       |
| type                | For Hive Activity, the activity type is HDinsightPig | Yes      |
| linkedServiceName   | Reference to the HDInsight cluster registered as a linked service. To learn about this linked service, see [Compute linked services](<compute_linked_services/_index.md>) article. | Yes      |
| scriptLinkedService | Reference to an Azure Storage Linked Service used to store the Pig script to be executed. Only **[Azure Blob Storage](<../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>)** and **[ADLS Gen2](<../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>)** linked services are supported here. If you don't specify this Linked Service, the Azure Storage Linked Service defined in the HDInsight Linked Service is used. | No       |
| scriptPath          | Provide the path to the script file stored in the Azure Storage referred by scriptLinkedService. The file name is case-sensitive. | No       |
| getDebugInfo        | Specifies when the log files are copied to the Azure Storage used by HDInsight cluster (or) specified by scriptLinkedService. Allowed values: None, Always, or Failure. Default value: None. | No       |
| arguments           | Specifies an array of arguments for a Hadoop job. The arguments are passed as command-line arguments to each task. | No       |
| defines             | Specify parameters as key/value pairs for referencing within the Pig script. | No       |

## Related content
See the following articles that explain how to transform data in other ways: 

* [Hive activity](<transform_data_using_hadoop_hive.md>)
* [MapReduce activity](<transform_data_using_hadoop_map_reduce.md>)
* [Hadoop Streaming activity](<transform_data_using_hadoop_streaming.md>)
* [Spark activity](<transform_data_using_spark.md>)
* [.NET custom activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity)
* [Stored procedure activity](<transform_data_using_stored_procedure.md>)
