---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_create_custom_event_trigger/03_Advanced_filtering"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a custom event trigger to run a pipeline in Azure Data Factory - Advanced filtering

[← Use Data Factory to create a custom event trigger](<02_Use_Data_Factory_to_create_a_custo.md>) · [JSON schema →](<04_JSON_schema.md>) · section 3/5 of [Create a custom event trigger to run a pipeline in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to create a trigger in Azure Data Factory that runs a pipeline in response to a custom event published to Azure Event Grid.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger](https://learn.microsoft.com/en-us/azure/data-factory/how-to-create-custom-event-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Custom event triggers support advanced filtering capabilities, similar to [Event Grid advanced filtering](https://learn.microsoft.com/en-us/azure/data-factory/../event-grid/event-filtering#advanced-filtering). These conditional filters allow pipelines to trigger based on the _values_ of the event payload. For instance, you might have a field in the event payload named _Department_, and the pipeline should only trigger if _Department_ equals _Finance_. You might also specify complex logic, such as the _date_ field in list [1, 2, 3, 4, 5], the _month_ field *not* in the list [11, 12], and if the _tag_ field contains [Fiscal Year 2021, FiscalYear2021, or FY2021].

 ![Screenshot that shows setting advanced filters for a customer event trigger.](<../../_media/custom_event_5_advanced_filters_d002e9.png>)

As of today, custom event triggers support a *subset* of [advanced filtering operators](https://learn.microsoft.com/en-us/azure/data-factory/../event-grid/event-filtering#advanced-filtering) in Event Grid. The following filter conditions are supported:

* `NumberIn`
* `NumberNotIn`
* `NumberLessThan`
* `NumberGreaterThan`
* `NumberLessThanOrEquals`
* `NumberGreaterThanOrEquals`
* `BoolEquals`
* `StringContains`
* `StringBeginsWith`
* `StringEndsWith`
* `StringIn`
* `StringNotIn`

Select **+ New** to add new filter conditions.

Custom event triggers also obey the [same limitations as Event Grid](https://learn.microsoft.com/en-us/azure/data-factory/../event-grid/event-filtering#limitations), such as:

* 5 advanced filters and 25 filter values across all the filters per custom event trigger.
* 512 characters per string value.
* 5 values for `in` and `not in` operators.
* Keys can't have the `.` (dot) character in them, for example, `john.doe@contoso.com`. Currently, there's no support for escape characters in keys.
* The same key can be used in more than one filter.

Data Factory relies on the latest general availability (GA) version of the [Event Grid API](https://learn.microsoft.com/en-us/azure/data-factory/../event-grid/whats-new). As new API versions get to the GA stage, Data Factory expands its support for more advanced filtering operators.
