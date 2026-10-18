---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_synapse_notebook/02_Settings_tab"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by running a Synapse Notebook - Settings tab

[← Add a Notebook activity for Synapse to a pipeline with UI](<01_Add_a_Notebook_activity_for_Synaps.md>) · [Azure Synapse Analytics Notebook activity definition →](<03_Azure_Synapse_Analytics_Notebook_a.md>) · section 2/4 of [Transform data by running a Synapse Notebook](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to process or transform data by running a Synapse notebook in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Select the new Synapse Notebook activity on the canvas if it is not already selected.

2. Select the Settings tab.

3. Expand the Notebook list, you can select an existing notebook in the linked Azure Synapse Analytics (Artifacts).

4. Click the Open button to open the page of the linked service where the selected notebook is located.

> **Note**
>
> If the Workspace resource ID in the linked service is empty, the Open button will be disabled.
> 
> ![Screenshot of the open button is disabled.](<../../_media/resource_id_empty_a922a1.png>)

5. Select the **Settings** tab and choose the notebook, and optional base parameters to pass to the notebook.

    ![Screenshot of the Settings tab for a Notebook activity.](<../../_media/notebook_activity_settings_2df539.png>)

6. (Optional) You can fill in information for Synapse notebook. If the following settings are empty, the settings of the Synapse notebook itself will be used to run; if the following settings are not empty, these settings will replace the settings of the Synapse notebook itself.

     |  Property   | Description   |  
     | ----- | ----- |  
     |Spark pool | Reference to the Spark pool. You can select Apache Spark pool from the list. | 
     |Executor size | Number of cores and memory to be used for executors allocated in the specified Apache Spark pool for the session. For dynamic content, valid values are Small/Medium/Large/XLarge/XXLarge. |  
     |Dynamically allocate executors| This setting maps to the dynamic allocation property in Spark configuration for Spark Application executors allocation.|
     |Min executors| Min number of executors to be allocated in the specified Spark pool for the job.|
     |Max executors| Max number of executors to be allocated in the specified Spark pool for the job.|
     |Driver size| Number of cores and memory to be used for driver given in the specified Apache Spark pool for the job.|
