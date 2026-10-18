---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sap_change_data_capture/02_Transform_data_with_the_SAP_CDC_co"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-change-data-capture"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data from an SAP ODP source using the SAP CDC connector in Azure Data Factory or Azure Synapse Analytics - Transform data with the SAP CDC connector

[← Supported capabilities](<01_Supported_capabilities.md>) · [overview ↑](<_index.md>) · section 2/2 of [Transform data from an SAP ODP source using the SAP CDC connector in Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to transform data from an SAP ODP source by using mapping data flows in Azure Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-change-data-capture](https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-change-data-capture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The raw SAP ODP change feed is difficult to interpret and updating it correctly to a sink can be a challenge. For example, technical attributes associated with each row (like ODQ_CHANGEMODE) have to be understood to apply the changes to the sink correctly. Also, an extract of change data from ODP can contain multiple changes to the same key (for example, the same sales order). It's therefore important to respect the order of changes, while at the same time optimizing performance by processing the changes in parallel.
Moreover, managing a change data capture feed also requires keeping track of state, for example in order to provide built-in mechanisms for error recovery.
Azure data factory mapping data flows take care of all such aspects. Therefore, SAP CDC connectivity is part of the mapping data flow experience. Thus, users can concentrate on the required transformation logic without having to bother with the technical details of data extraction.

To get started, create a pipeline with a mapping data flow.

![Screenshot of add data flow activity in pipeline.](<../../_media/sap_change_data_capture_pipeline_dataflo_8b1744.png>)

Next, specify a staging linked service and staging folder in Azure Data Lake Gen2, which serves as an intermediate storage for data extracted from SAP.

 >**Note**
   > - The staging linked service cannot use a self-hosted integration runtime.
   > - The staging folder should be considered an internal storage of the SAP CDC connector. For further optimizations of the SAP CDC runtime, implementation details, like the file format used for the staging data, might change. We therefore recommend not to use the staging folder for other purposes, e.g. as a source for other copy activities or mapping data flows.

![Screenshot of specify staging folder in data flow activity.](<../../_media/sap_change_data_capture_staging_folder_7ee5fe.png>)

The **Checkpoint Key** is used by the SAP CDC runtime to store status information about the change data capture process. This, for example, allows SAP CDC mapping data flows to automatically recover from error situations, or know whether a change data capture process for a given data flow has already been established. It is therefore important to use a unique **Checkpoint Key** for each source. Otherwise status information of one source will be overwritten by another source.

>**Note**
   > - To avoid conflicts, a unique ID is generated as **Checkpoint Key** by default.
   > - When using parameters to leverage the same data flow for multiple sources, make sure to parametrize the **Checkpoint Key** with unique values per source.
   > - The **Checkpoint Key** property is not shown if the **Run mode** within the SAP CDC source is set to **Full on every run** (see next section), because in this case no change data capture process is established.

![Screenshot of checkpoint key property in data flow activity.](<../../_media/sap_change_data_capture_checkpoint_key_527203.png>)

### Parameterized checkpoint keys

Checkpoint keys are required to manage the status of change data capture processes. For efficient management, you can parameterize the checkpoint key to allow connections to different sources. Here's how you can implement a parameterized checkpoint key:

1. Create a global parameter to store the checkpoint key at the pipeline level to ensure consistency across executions:

   ```json
   "parameters": {
    "checkpointKey": {
        "type": "string",
        "defaultValue": "YourStaticCheckpointKey"
    }
   } 
   ```

1. Programmatically set the checkpoint key to invoke the pipeline with the desired value each time it runs. Here's an example of a REST call using the parameterized checkpoint key:

   ```json
   PUT https://management.azure.com/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DataFactory/factories/{factoryName}/pipelines/{pipelineName}?api-version=2018-06-01
   Content-Type: application/json
   {
       "properties": {
           "activities": [
               // Your activities here
           ],
           "parameters": {
               "checkpointKey": {
                   "type": "String",
                   "defaultValue": "YourStaticCheckpointKey"
               }
           }
       }
   }
   ```

For more detailed information refer to [Advanced topics for the SAP CDC connector](<../../10_SAP_Knowledge_Center/sap_change_data_capture_advanced_topics.md>).

### Mapping data flow properties

To create a mapping data flow using the SAP CDC connector as a source, complete the following steps:

1.	In ADF Studio, go to the **Data flows** section of the **Author** hub, select the **…** button to drop down the **Data flow actions** menu, and select the **New data flow** item. Turn on debug mode by using the **Data flow debug** button in the top bar of data flow canvas.

    ![Screenshot of the data flow debug button in mapping data flow.](<../../_media/sap_change_data_capture_mapping_data_flo_8fda5c.png>)

1. In the mapping data flow editor, select **Add Source**.

    ![Screenshot of add source in mapping data flow.](<../../_media/sap_change_data_capture_mapping_data_flo_725678.png>)

1. On the tab **Source settings**, select a prepared SAP CDC dataset or select the **New** button to create a new one. Alternatively, you can also select **Inline** in the **Source type** property and continue without defining an explicit dataset.

    ![Screenshot of the select dataset option in source settings of mapping data flow source.](<../../_media/sap_change_data_capture_mapping_data_flo_d7c0b5.png>)

1. On the tab **Source options**, select the option **Full on every run** if you want to load full snapshots on every execution of your mapping data flow. Select **Full on the first run, then incremental** if you want to subscribe to a change feed from the SAP source system including an initial full data snapshot. In this case, the first run of your pipeline performs a delta initialization, which means it creates an ODP delta subscription in the source system and returns a current full data snapshot. Subsequent pipeline runs only return incremental changes since the preceding run. The option **incremental changes only** creates an ODP delta subscription without returning an initial full data snapshot in the first run. Again, subsequent runs return incremental changes since the preceding run only. Both incremental load options require to specify the keys of the ODP source object in the **Key columns** property.

    ![Screenshot of the run mode property in source options of mapping data flow source.](<../../_media/sap_change_data_capture_mapping_data_flo_e5d428.png>)

    ![Screenshot of the key columns selection in source options of mapping data flow source.](<../../_media/sap_change_data_capture_mapping_data_flo_e30877.png>)

1. For the tabs **Projection**, **Optimize** and **Inspect**, follow [mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>).

### Optimizing performance of full or initial loads with source partitioning

If **Run mode** is set to **Full on every run** or **Full on the first run, then incremental**, the tab **Optimize** offers a selection and partitioning type called **Source**. This option allows you to specify multiple partition (that is, filter) conditions to chunk a large source data set into multiple smaller portions. For each partition, the SAP CDC connector triggers a separate extraction process in the SAP source system.

![Screenshot of the partitioning options in optimize of mapping data flow source.](<../../_media/sap_change_data_capture_mapping_data_flo_9a705d.png>)

If partitions are equally sized, source partitioning can linearly increase the throughput of data extraction. To achieve such performance improvements, sufficient resources are required in the SAP source system, the virtual machine hosting the self-hosted integration runtime, and the Azure integration runtime.

## Related content

- [Overview and architecture of the SAP CDC capabilities](<../../10_SAP_Knowledge_Center/sap_change_data_capture_introduction_architec/_index.md>)
- [Replicate multiple objects from SAP via SAP CDC](<../../13_Authoring_Deployment_and_Scenarios/solution_template_replicate_multiple_objects.md>)
- [SAP CDC advanced topics](<../../10_SAP_Knowledge_Center/sap_change_data_capture_advanced_topics.md>)
