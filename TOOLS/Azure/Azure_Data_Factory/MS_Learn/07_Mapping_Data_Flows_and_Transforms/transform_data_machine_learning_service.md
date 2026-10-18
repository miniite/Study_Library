---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_machine_learning_service"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-machine-learning-service"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Execute Azure Machine Learning pipelines in Azure Data Factory and Synapse Analytics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-machine-learning-service)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to run your Azure Machine Learning pipelines in your Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-machine-learning-service](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-machine-learning-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Azure Machine Learning activity](https://learn.microsoft.com/en-us/fabric/data-factory/azure-machine-learning-activity).

Run your Azure Machine Learning pipelines as a step in your Azure Data Factory and Synapse Analytics pipelines. The Machine Learning Execute Pipeline activity enables batch prediction scenarios such as identifying possible loan defaults, determining sentiment, and analyzing customer behavior patterns.

The below video features a six-minute introduction and demonstration of this feature.

> [!VIDEO https://learn.microsoft.com/Shows/Azure-Friday/How-to-execute-Azure-Machine-Learning-service-pipelines-in-Azure-Data-Factory/player]

## Create a Machine Learning Execute Pipeline activity with UI

To use a Machine Learning Execute Pipeline activity in a pipeline, complete the following steps:

1. Search for _Machine Learning_ in the pipeline Activities pane, and drag a Machine Learning Execute Pipeline activity to the pipeline canvas.
1. Select the new Machine Learning Execute Pipeline activity on the canvas if it is not already selected, and its  **Settings** tab, to edit its details.

   ![Shows the UI for a Machine Learning Execute Pipeline activity.](<../_media/machine_learning_execute_pipeline_activi_99d54d.png>)

1. Select an existing or create a new Azure Machine Learning linked service, and provide details of the pipeline and experiment, and any pipeline parameters or data path assignments required for the pipeline.

## Syntax

```json
{
    "name": "Machine Learning Execute Pipeline",
    "type": "AzureMLExecutePipeline",
    "linkedServiceName": {
        "referenceName": "AzureMLService",
        "type": "LinkedServiceReference"
    },
    "typeProperties": {
        "mlPipelineId": "machine learning pipeline ID",
        "experimentName": "experimentName",
        "mlPipelineParameters": {
            "mlParameterName": "mlParameterValue"
        }
    }
}

```

## Type properties

Property | Description | Allowed values | Required
-------- | ----------- | -------------- | --------
name | Name of the activity in the pipeline | String | Yes
type | Type of activity is 'AzureMLExecutePipeline' | String | Yes
linkedServiceName | Linked Service to Azure Machine Learning | Linked service reference | Yes
mlPipelineId | ID of the published Azure Machine Learning pipeline | String (or expression with resultType of string) | Yes
experimentName | Run history experiment name of the Machine Learning pipeline run | String (or expression with resultType of string) | No
mlPipelineParameters | Key, Value pairs to be passed to the published Azure Machine Learning pipeline endpoint. Keys must match the names of pipeline parameters defined in the published Machine Learning pipeline | Object with key value pairs (or Expression with resultType object) | No
mlParentRunId | The parent Azure Machine Learning pipeline run ID | String (or expression with resultType of string) | No
dataPathAssignments | Dictionary used for changing datapaths in Azure Machine Learning. Enables the switching of datapaths | Object with key value pairs | No
continueOnStepFailure | Whether to continue execution of other steps in the Machine Learning pipeline run if a step fails | boolean | No

> **Note**
> To populate the dropdown items in Machine Learning pipeline name and ID, the user needs to have permission to list ML pipelines. The UI calls AzureMLService APIs directly using the logged in user's credentials.  The discovery time for the dropdown items would be much longer when using Private Endpoints.

## Related content
See the following articles that explain how to transform data in other ways:

* [Execute Data Flow activity](<control_flow_execute_data_flow_activity/_index.md>)
* [Hive activity](<transform_data_using_hadoop_hive.md>)
* [Pig activity](<transform_data_using_hadoop_pig.md>)
* [MapReduce activity](<transform_data_using_hadoop_map_reduce.md>)
* [Hadoop Streaming activity](<transform_data_using_hadoop_streaming.md>)
* [Spark activity](<transform_data_using_spark.md>)
* [.NET custom activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity)
* [Stored procedure activity](<transform_data_using_stored_procedure.md>)
