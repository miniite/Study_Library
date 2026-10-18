---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_create_custom_event_trigger/01_Event_and_trigger_use_cases_Set_up"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a custom event trigger to run a pipeline in Azure Data Factory - Event and trigger use cases + Set up a custom topic in Event Grid

[← overview](<_index.md>) · [Use Data Factory to create a custom event trigger →](<02_Use_Data_Factory_to_create_a_custo.md>) · section 1/5 of [Create a custom event trigger to run a pipeline in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to create a trigger in Azure Data Factory that runs a pipeline in response to a custom event published to Azure Event Grid.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger](https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Event and trigger use cases

Triggers can be fired by various events, including:

**Blob Created**: When a new file is uploaded to a specified container.
**Blob Deleted**: When a file is removed from the container.
**Blob Modified**: When an existing file is updated.

You can use events to dynamically control your pipeline executions. For example, when a new data file is uploaded to the 'incoming' folder in Azure Blob Storage, a trigger can automatically start a pipeline to process the data, ensuring timely data integration.

To use the custom event trigger in Data Factory, you need to *first* set up a [custom topic in Event Grid](https://learn.microsoft.com/en-us/azure/data-factory/../event-grid/custom-topics).

Go to Event Grid and create the topic yourself. For more information on how to create the custom topic, see Event Grid [portal tutorials](https://learn.microsoft.com/en-us/azure/data-factory/../event-grid/custom-topics#azure-portal-tutorials) and [Azure CLI tutorials](https://learn.microsoft.com/en-us/azure/data-factory/../event-grid/custom-topics#azure-cli-tutorials).

> **Note**
> The workflow is different from a storage event trigger. Here, Data Factory doesn't set up the topic for you.

Data Factory expects events to follow the [Event Grid event schema](https://learn.microsoft.com/en-us/azure/data-factory/../event-grid/event-schema). Make sure that event payloads have the following fields:

```json
[
  {
    "topic": string,
    "subject": string,
    "id": string,
    "eventType": string,
    "eventTime": string,
    "data":{
      object-unique-to-each-publisher
    },
    "dataVersion": string,
    "metadataVersion": string
  }
]
```
