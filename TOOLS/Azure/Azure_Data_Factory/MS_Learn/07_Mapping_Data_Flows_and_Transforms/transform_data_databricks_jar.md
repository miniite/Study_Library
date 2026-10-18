---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_databricks_jar"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-jar"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by running a Jar activity in Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-jar)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to process or transform data by running a Databricks Jar within an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-jar](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-jar); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Azure Databricks activity](https://learn.microsoft.com/en-us/fabric/data-factory/azure-databricks-activity).

The Azure Databricks Jar Activity in a [pipeline](<../04_Core_Concepts/concepts_pipelines_activities/_index.md>) runs a Spark Jar in your Azure Databricks cluster. This article builds on the [data transformation activities](<transform_data/_index.md>) article, which presents a general overview of data transformation and the supported transformation activities. Azure Databricks is a managed platform for running Apache Spark.

For an eleven-minute introduction and demonstration of this feature, watch the following video:

> [!VIDEO https://learn.microsoft.com/Shows/Azure-Friday/Execute-Jars-and-Python-scripts-on-Azure-Databricks-using-Data-Factory/player]

## Add a Jar activity for Azure Databricks to a pipeline with UI

To use a Jar activity for Azure Databricks in a pipeline, complete the following steps:

1. Search for _Jar_ in the pipeline Activities pane, and drag a Jar activity to the pipeline canvas.
1. Select the new Jar activity on the canvas if it is not already selected.
1. Select the  **Azure Databricks** tab to select or create a new Azure Databricks linked service that will execute the Jar activity.

   ![Shows the UI for a Jar activity.](<../_media/jar_activity_b59ed3.png>)

1. Select the **Settings** tab and specify a class name to be executed on Azure Databricks, optional parameters to be passed to the Jar, and libraries to be installed on the cluster to execute the job.

   ![Shows the UI for the Settings tab for a Jar activity.](<../_media/jar_settings_451db0.png>)

## Databricks Jar activity definition

Here's the sample JSON definition of a Databricks Jar Activity:

```json
{
    "name": "SparkJarActivity",
    "type": "DatabricksSparkJar",
    "linkedServiceName": {
        "referenceName": "AzureDatabricks",
        "type": "LinkedServiceReference"
    },
    "typeProperties": {
        "mainClassName": "org.apache.spark.examples.SparkPi",
        "parameters": [ "10" ],
        "libraries": [
            {
                "jar": "dbfs:/docs/sparkpi.jar"
            }
        ]
    }
}

```

## Databricks Jar activity properties

The following table describes the JSON properties used in the JSON
definition:

|Property|Description|Required|
|:--|---|:-:|
|name|Name of the activity in the pipeline.|Yes|
|description|Text describing what the activity does.|No|
|type|For Databricks Jar Activity, the activity type is DatabricksSparkJar.|Yes|
|linkedServiceName|Name of the Databricks Linked Service on which the Jar activity runs. To learn about this linked service, see [Compute linked services](<compute_linked_services/_index.md>) article.|Yes|
|mainClassName|The full name of the class containing the main method to be executed. This class must be contained in a JAR provided as a library. A JAR file can contain multiple classes. Each of the classes can contain a main method.|Yes|
|parameters|Parameters that will be passed to the main method. This property is an array of strings.|No|
|libraries|A list of libraries to be installed on the cluster that will execute the job. It can be an array of <string, object>|Yes (at least one containing the mainClassName method)|

> **Note**
> **Known Issue** - When using the same [Interactive cluster](<compute_linked_services/06_Azure_Databricks_linked_service.md#example---using-existing-interactive-cluster-in-databricks>) for running concurrent Databricks Jar activities (without cluster restart), there is a known issue in Databricks where in parameters of the 1st activity will be used by following activities as well. Hence resulting to incorrect parameters being passed to the subsequent jobs. To mitigate this use a [Job cluster](<compute_linked_services/06_Azure_Databricks_linked_service.md#example---using-new-job-cluster-in-databricks>) instead.

## Supported libraries for databricks activities

In the previous Databricks activity definition, you specified these library types: `jar`, `egg`, `maven`, `pypi`, `cran`.

```json
{
    "libraries": [
        {
            "jar": "dbfs:/mnt/libraries/library.jar"
        },
        {
            "egg": "dbfs:/mnt/libraries/library.egg"
        },
        {
            "maven": {
                "coordinates": "org.jsoup:jsoup:1.7.2",
                "exclusions": [ "slf4j:slf4j" ]
            }
        },
        {
            "pypi": {
                "package": "simplejson",
                "repo": "http://my-pypi-mirror.com"
            }
        },
        {
            "cran": {
                "package": "ada",
                "repo": "https://cran.us.r-project.org"
            }
        }
    ]
}

```

For more information, see the [Databricks documentation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/api/latest/libraries#managedlibrarieslibrary) for library types.

## How to upload a library in Databricks

### You can use the Workspace UI:

1. [Use the Databricks workspace UI](https://learn.microsoft.com/en-us/azure/databricks/libraries/cluster-libraries#install-a-library-on-a-cluster)

2. To obtain the dbfs path of the library added using UI, you can use [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/fs-commands#databricks-fs-ls).

   Typically the Jar libraries are stored under dbfs:/FileStore/jars while using the UI. You can list all through the CLI: *databricks fs ls dbfs:/FileStore/job-jars*

### Or you can use the Databricks CLI:

1. Follow [Copy the library using Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/fs-commands#databricks-fs-cp)

2. Use Databricks CLI [(installation steps)](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#compute-commands)

   As an example, to copy a JAR to dbfs:
   `dbfs cp SparkPi-assembly-0.1.jar dbfs:/docs/sparkpi.jar`

## Related content

For an eleven-minute introduction and demonstration of this feature, watch the [video](https://learn.microsoft.com/en-us/Shows/Azure-Friday/Execute-Jars-and-Python-scripts-on-Azure-Databricks-using-Data-Factory/player).
