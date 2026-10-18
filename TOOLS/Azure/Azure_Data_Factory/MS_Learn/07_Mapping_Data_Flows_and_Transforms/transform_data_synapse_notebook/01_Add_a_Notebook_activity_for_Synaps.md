---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_synapse_notebook/01_Add_a_Notebook_activity_for_Synaps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by running a Synapse Notebook - Add a Notebook activity for Synapse to a pipeline with UI

[← overview](<_index.md>) · [Settings tab →](<02_Settings_tab.md>) · section 1/4 of [Transform data by running a Synapse Notebook](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to process or transform data by running a Synapse notebook in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a Notebook activity for Synapse in a pipeline, complete the following steps:

## General settings

1. Search for _Notebook_ in the pipeline Activities pane, and drag a Notebook activity under the Synapse to the pipeline canvas.
2. Select the new Notebook activity on the canvas if it is not already selected.
3. In the General settings, enter sample for Name.
4. (Option) You can also enter a description.
5. Timeout: Maximum amount of time an activity can run. Default is 12 hours, and the maximum amount of time allowed is 7 days. Format is in D.HH:MM:SS.
6. Retry: Maximum number of retry attempts.
7. Retry interval (sec): The number of seconds between each retry attempt.
8. Secure output: When checked, output from the activity won't be captured in logging.
9. Secure input: When checked, input from the activity won't be captured in logging.

## Azure Synapse Analytics (Artifacts) settings

Select the  **Azure Synapse Analytics (Artifacts)** tab to select or create a new [Azure Synapse Analytics linked service](<../compute_linked_services/06_Azure_Databricks_linked_service.md#azure-synapse-analytics-linked-service>) that will execute the Notebook activity. 

![Screenshot of the linked service tab for a Notebook activity.](<../../_media/notebook_activity_df6af8.png>)
