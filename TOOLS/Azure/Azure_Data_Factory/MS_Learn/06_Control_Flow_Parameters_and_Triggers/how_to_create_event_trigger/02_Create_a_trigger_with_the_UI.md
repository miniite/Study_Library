---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_create_event_trigger/02_Create_a_trigger_with_the_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-event-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a trigger that runs a pipeline in response to a storage event - Create a trigger with the UI

[← Storage event trigger considerations](<01_Storage_event_trigger_consideratio.md>) · [JSON schema →](<03_JSON_schema.md>) · section 2/5 of [Create a trigger that runs a pipeline in response to a storage event](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to create a trigger in Azure Data Factory or Azure Synapse Analytics that runs a pipeline in response to an event.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-event-trigger](https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-event-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section shows you how to create a storage event trigger within the Azure Data Factory and Azure Synapse Analytics pipeline user interface (UI).

1. Switch to the **Edit** tab in Data Factory or the **Integrate** tab in Azure Synapse Analytics.

1. On the menu, select **Trigger**, and then select **New/Edit**.

1. On the **Add Triggers** page, select **Choose trigger**, and then select **+ New**.

1. Select the trigger type **Storage events**.

    # [Azure Data Factory](#tab/data-factory)
    ![Screenshot that shows creating a new storage event trigger in the Data Factory UI.](<../../_media/event_based_trigger_image_1_6da94c.png>)
    # [Azure Synapse Analytics](#tab/synapse-analytics)
    ![Screenshot that shows creating a new storage event trigger in the Azure Synapse Analytics UI.](<../../_media/event_based_trigger_image_1_synapse_719a1e.png>)

1. Select your storage account from the Azure subscription dropdown list or manually by using its storage account resource ID. Choose the container on which you want the events to occur. Container selection is required, but selecting all containers can lead to a large number of events.

1. The `Blob path begins with` and `Blob path ends with` properties allow you to specify the containers, folders, and blob names for which you want to receive events. Your storage event trigger requires at least one of these properties to be defined. You can use various patterns for both `Blob path begins with` and `Blob path ends with` properties, as shown in the examples later in this article.

    * `Blob path begins with`: The blob path must start with a folder path. Valid values include `2018/` and `2018/april/shoes.csv`. This field can't be selected if a container isn't selected.
    * `Blob path ends with`: The blob path must end with a file name or extension. Valid values include `shoes.csv` and `.csv`. Container and folder names, when specified, must be separated by a `/blobs/` segment. For example, a container named `orders` can have a value of `/orders/blobs/2018/april/shoes.csv`. To specify a folder in any container, omit the leading `/` character. For example, `april/shoes.csv` triggers an event on any file named `shoes.csv` in a folder called `april` in any container.
   
    Note that `Blob path begins with` and `Blob path ends with` are the only pattern matching allowed in a storage event trigger. Other types of wildcard matching aren't supported for the trigger type.

1. Select whether your trigger responds to a **Blob created** event, a **Blob deleted** event, or both. In your specified storage location, each event triggers the Data Factory and Azure Synapse Analytics pipelines associated with the trigger.

    ![Screenshot that shows a storage event trigger creation page.](<../../_media/event_based_trigger_image_2_61ec7e.png>)

1. Select whether or not your trigger ignores blobs with zero bytes.

1. After you configure your trigger, select **Next: Data preview**. This screen shows the existing blobs matched by your storage event trigger configuration. Make sure you have specific filters. Configuring filters that are too broad can match a large number of files that were created or deleted and might significantly affect your cost. After your filter conditions are verified, select **Finish**.

    ![Screenshot that shows the storage event trigger preview page.](<../../_media/event_based_trigger_image_3_177985.png>)

1. To attach a pipeline to this trigger, go to the pipeline canvas and select **Trigger** > **New/Edit**. When the side pane appears, select the **Choose trigger** dropdown list and select the trigger you created. Select **Next: Data preview** to confirm that the configuration is correct. Then select **Next** to validate that the data preview is correct.

1. If your pipeline has parameters, you can specify them on the **Trigger Run Parameters** side pane. The storage event trigger captures the folder path and file name of the blob into the properties `@triggerBody().folderPath` and `@triggerBody().fileName`. To use the values of these properties in a pipeline, you must map the properties to pipeline parameters. After you map the properties to parameters, you can access the values captured by the trigger through the `@pipeline().parameters.parameterName` expression throughout the pipeline. For a detailed explanation, see [Reference trigger metadata in pipelines](<../how_to_use_trigger_parameterization.md>).

   ![Screenshot that shows storage event trigger mapping properties to pipeline parameters.](<../../_media/event_based_trigger_image_4_141b23.png>)

   In the preceding example, the trigger is configured to fire when a blob path ending in .csv is created in the folder _event-testing_ in the container _sample-data_. The `folderPath` and `fileName` properties capture the location of the new blob. For example, when MoviesDB.csv is added to the path _sample-data/event-testing_, `@triggerBody().folderPath` has a value of `sample-data/event-testing` and `@triggerBody().fileName` has a value of `moviesDB.csv`. These values are mapped, in the example, to the pipeline parameters `sourceFolder` and `sourceFile`, which can be used throughout the pipeline as `@pipeline().parameters.sourceFolder` and `@pipeline().parameters.sourceFile`, respectively.

1. After you're finished, select **Finish**.
