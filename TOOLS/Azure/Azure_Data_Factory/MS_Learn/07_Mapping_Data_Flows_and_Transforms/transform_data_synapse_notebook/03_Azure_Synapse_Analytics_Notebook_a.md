---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_synapse_notebook/03_Azure_Synapse_Analytics_Notebook_a"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by running a Synapse Notebook - Azure Synapse Analytics Notebook activity definition

[← Settings tab](<02_Settings_tab.md>) · [Run another Synapse notebook →](<04_Run_another_Synapse_notebook.md>) · section 3/4 of [Transform data by running a Synapse Notebook](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to process or transform data by running a Synapse notebook in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here is the sample JSON definition of an Azure Synapse Analytics Notebook Activity:

```json
{
    "activities": [
            {
                "name": "demo",
                "description": "description",
                "type": "SynapseNotebook",
                "dependsOn": [],
                "policy": {
                    "timeout": "7.00:00:00",
                    "retry": 0,
                    "retryIntervalInSeconds": 30,
                    "secureOutput": false,
                    "secureInput": false
                },
                "userProperties": [
                    {
                        "name": "testproperties",
                        "value": "test123"
                    }
                ],
                "typeProperties": {
                    "notebook": {
                        "referenceName": {
                            "value": "Notebookname",
                            "type": "Expression"
                        },
                        "type": "NotebookReference"
                    },
                    "parameters": {
                        "test": {
                            "value": "testvalue",
                            "type": "string"
                        }
                    },
                    "snapshot": true,
                    "sparkPool": {
                        "referenceName": {
                            "value": "SampleSpark",
                            "type": "Expression"
                        },
                        "type": "BigDataPoolReference"
                    }
                },
                "linkedServiceName": {
                    "referenceName": "AzureSynapseArtifacts1",
                    "type": "LinkedServiceReference"
                }
            }
        ]
    }
```

## Azure Synapse Analytics Notebook activity properties

The following table describes the JSON properties used in the JSON
definition:

|Property|Description|Required|
|---|---|---|
|name|Name of the activity in the pipeline.|Yes|
|description|Text describing what the activity does.|No|
|type|For Azure Synapse Analytics Notebook Activity, the activity type is SynapseNotebook.|Yes|
|notebook|The name of the notebook to be run in the Azure Synapse Analytics. |Yes|
|sparkPool|The spark pool required to run Azure Synapse Analytics Notebook.|No|
|parameter|Parameter required to run Azure Synapse Analytics Notebook. For more information see [Transform data by running a Synapse notebook](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/synapse-notebook-activity#assign-parameters-values-from-a-pipeline)|No|

## Designate a parameters cell

Azure Data Factory looks for the parameters cell and uses the values as defaults for the parameters passed in at execution time. The execution engine will add a new cell beneath the parameters cell with input parameters to overwrite the default values. You can refer to [Transform data by running a Synapse notebook](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/synapse-notebook-activity#designate-a-parameters-cell).

## Read Synapse notebook cell output value

You can read notebook cell output value in activity, for this panel, you can refer to [Transform data by running a Synapse notebook](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/synapse-notebook-activity#read-synapse-notebook-cell-output-value).
