---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_databricks_job"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-job"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by running a Databricks job

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-job)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to process or transform data by running a Databricks job in Azure Data Factory pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-job](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Azure Databricks activity](https://learn.microsoft.com/en-us/fabric/data-factory/azure-databricks-activity).

The Azure Databricks Job Activity in a [pipeline](<../04_Core_Concepts/concepts_pipelines_activities/_index.md>) runs Databricks jobs in your Azure Databricks workspace, including serverless jobs. This article builds on the [data transformation activities](<transform_data/_index.md>) article, which presents a general overview of data transformation and the supported transformation activities. Azure Databricks is a managed platform for running Apache Spark.

You can create a Databricks job directly through the Azure Data Factory Studio user interface.

## Add a Job activity for Azure Databricks to a pipeline with UI

To use a Job activity for Azure Databricks in a pipeline, complete the following steps:

1. Search for _Job_ in the pipeline Activities pane, and drag a Job activity to the pipeline canvas.
1. Select the new Job activity on the canvas if it isn't already selected.
1. Select the **Azure Databricks** tab to select or create a new Azure Databricks linked service.

   > [!Note]
   > The Azure Databricks Job activity automatically runs on serverless clusters, so you don't need to specify a cluster in your linked service configuration. Instead, choose the **Serverless** option.

   ![Screenshot of the UI for a Job activity, with the Azure Databricks tab highlighted.](<../_media/job_activity_436cca.png>)
   
1. Select the **Settings** tab and specify the job to be executed on Azure Databricks, optional base parameters to be passed to the job, and any other libraries to be installed on the cluster to execute the job.

    ![Screenshot of the UI for a Job activity, with the Settings tab highlighted.](<../_media/job_settings_b83031.png>)

## Databricks Job activity definition

Here's the sample JSON definition of a Databricks Job Activity:

```json
{
    "activity": {
        "name": "MyActivity",
        "description": "MyActivity description",
        "type": "DatabricksJob",
        "linkedServiceName": {
            "referenceName": "MyDatabricksLinkedservice",
            "type": "LinkedServiceReference"
        },
        "typeProperties": {
            "jobID": "012345678910112",
            "jobParameters": {
                "testParameter": "testValue"
            },
        }
    }
}
```

## Databricks Job activity properties

The following table describes the JSON properties used in the JSON
definition:

|Property|Description|Required|
|---|---|---|
|name|Name of the activity in the pipeline.|Yes|
|description|Text describing what the activity does.|No|
|type|For Databricks Job Activity, the activity type is DatabricksJob.|Yes|
|linkedServiceName|Name of the Databricks Linked Service on which the Databricks job runs. To learn about this linked service, see [Compute linked services](<compute_linked_services/_index.md>) article.|Yes|
|jobId|The ID of the job to be run in the Databricks Workspace.|Yes|
|jobParameters|An array of Key-Value pairs. Job parameters can be used for each activity run. If the job takes a parameter that isn't specified, the job uses the default value. For more information about parameters, see, [Databricks Jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/job-parameters).|No|

## Passing parameters between jobs and pipelines

You can pass parameters to jobs using *jobParameters* property in Databricks activity.

> **Note**
> Job parameters are only supported in Self-hosted IR version 5.52.0.0 or greater.
