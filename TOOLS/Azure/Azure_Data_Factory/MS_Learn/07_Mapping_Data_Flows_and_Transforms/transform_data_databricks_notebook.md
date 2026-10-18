---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_databricks_notebook"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by running a Databricks notebook

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-notebook)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to process or transform data by running a Databricks notebook in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Azure Databricks activity](https://learn.microsoft.com/en-us/fabric/data-factory/azure-databricks-activity).

The Azure Databricks Notebook Activity in a [pipeline](<../04_Core_Concepts/concepts_pipelines_activities/_index.md>) runs a Databricks notebook in your Azure Databricks workspace. This article builds on the [data transformation activities](<transform_data/_index.md>) article, which presents a general overview of data transformation and the supported transformation activities. Azure Databricks is a managed platform for running Apache Spark.

You can create a Databricks notebook with an ARM template using JSON, or directly through the Azure Data Factory Studio user interface. For a step-by-step walkthrough of how to create a Databricks notebook activity using the user interface, reference the tutorial [Run a Databricks notebook with the Databricks Notebook Activity in Azure Data Factory](<../03_Tutorials/transform_data_using_databricks_notebook/_index.md>).

## Add a Notebook activity for Azure Databricks to a pipeline with UI

To use a Notebook activity for Azure Databricks in a pipeline, complete the following steps:

1. Search for _Notebook_ in the pipeline Activities pane, and drag a Notebook activity to the pipeline canvas.
1. Select the new Notebook activity on the canvas if it isn't already selected.
1. Select the  **Azure Databricks** tab to select or create a new Azure Databricks linked service that will execute the Notebook activity.

   ![Shows the UI for a Notebook activity.](<../_media/notebook_activity_677168.png>)

1. Select the **Settings** tab and specify the notebook path to be executed on Azure Databricks, optional base parameters to be passed to the notebook, and any other libraries to be installed on the cluster to execute the job.

   ![Shows the UI for the Settings tab for a Notebook activity.](<../_media/notebook_settings_e48357.png>)

## Databricks Notebook activity definition

Here's the sample JSON definition of a Databricks Notebook Activity:

```json
{
    "activity": {
        "name": "MyActivity",
        "description": "MyActivity description",
        "type": "DatabricksNotebook",
        "linkedServiceName": {
            "referenceName": "MyDatabricksLinkedservice",
            "type": "LinkedServiceReference"
        },
        "typeProperties": {
            "notebookPath": "/Users/user@example.com/ScalaExampleNotebook",
            "baseParameters": {
                "inputpath": "input/folder1/",
                "outputpath": "output/"
            },
            "libraries": [
                {
                "jar": "dbfs:/docs/library.jar"
                }
            ]
        }
    }
}
```

## Databricks Notebook activity properties

The following table describes the JSON properties used in the JSON
definition:

|Property|Description|Required|
|---|---|---|
|name|Name of the activity in the pipeline.|Yes|
|description|Text describing what the activity does.|No|
|type|For Databricks Notebook Activity, the activity type is DatabricksNotebook.|Yes|
|linkedServiceName|Name of the Databricks Linked Service on which the Databricks notebook runs. To learn about this linked service, see [Compute linked services](<compute_linked_services/_index.md>) article.|Yes|
|notebookPath|The absolute path of the notebook to be run in the Databricks Workspace. This path must begin with a slash.|Yes|
|baseParameters|An array of key-value pairs. Use base parameters for each activity run. If the notebook takes a parameter that you don't specify, the default value from the notebook is used. For more information about parameters, see [Databricks Notebooks](https://learn.microsoft.com/en-us/azure/databricks/jobs/task-parameters).|No|
|libraries|A list of libraries to be installed on the cluster that will execute the job. It can be an array of \<string, object>.|No|

## Supported libraries for Databricks activities

In the above Databricks activity definition, you specify these library types: *jar*, *egg*, *whl*, *maven*, *pypi*, *cran*.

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
            "whl": "dbfs:/mnt/libraries/mlflow-0.0.1.dev0-py2-none-any.whl"
        },
        {
            "whl": "dbfs:/mnt/libraries/wheel-libraries.wheelhouse.zip"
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

## Passing parameters between notebooks and pipelines

You can pass parameters to notebooks using *baseParameters* property in databricks activity.

In certain cases, you might require to pass back certain values from notebook back to the service, which can be used for control flow (conditional checks) in the service or be consumed by downstream activities (size limit is 2 MB).

1. In your notebook, you can call [dbutils.notebook.exit("returnValue")](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-workflows#python-1) and corresponding "returnValue" will be returned to the service.

2. You can consume the output in the service by using expression such as `@{activity('databricks notebook activity name').output.runOutput}`. 

   > **Important**
   > If you're passing JSON object, you can retrieve values by appending property names. Example: `@{activity('databricks notebook activity name').output.runOutput.PropertyName}`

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
