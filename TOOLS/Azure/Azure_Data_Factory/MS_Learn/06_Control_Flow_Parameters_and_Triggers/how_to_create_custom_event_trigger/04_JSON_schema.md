---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_create_custom_event_trigger/04_JSON_schema"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a custom event trigger to run a pipeline in Azure Data Factory - JSON schema

[← Advanced filtering](<03_Advanced_filtering.md>) · [Role-based access control →](<05_Role_based_access_control.md>) · section 4/5 of [Create a custom event trigger to run a pipeline in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to create a trigger in Azure Data Factory that runs a pipeline in response to a custom event published to Azure Event Grid.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger](https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table provides an overview of the schema elements that are related to custom event triggers.

| JSON element | Description | Type | Allowed values | Required |
|---|----------------------------|---|---|---|
| `scope` | The Azure Resource Manager resource ID of the Event Grid topic. | String | Azure Resource Manager ID | Yes. |
| `events` | The type of events that cause this trigger to fire. | Array of strings    |  | Yes, at least one value is expected. |
| `subjectBeginsWith` | The `subject` field must begin with the provided pattern for the trigger to fire. For example, *factories* only fire the trigger for event subjects that start with *factories*. | String   | | No. |
| `subjectEndsWith` | The `subject` field must end with the provided pattern for the trigger to fire. | String   | | No. |
| `advancedFilters` | List of JSON blobs, each specifying a filter condition. Each blob specifies `key`, `operatorType`, and `values`. | List of JSON blobs | | No. |
