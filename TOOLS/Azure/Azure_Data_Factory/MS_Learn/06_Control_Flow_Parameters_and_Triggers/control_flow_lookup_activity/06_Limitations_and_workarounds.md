---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/06_Limitations_and_workarounds"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-lookup-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lookup activity in Azure Data Factory and Azure Synapse Analytics - Limitations and workarounds

[← Example](<05_Example.md>) · [overview ↑](<_index.md>) · section 6/6 of [Lookup activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to use the Lookup Activity in Azure Data Factory and Azure Synapse Analytics to look up a value from an external source. This output can be further referenced by succeeding activities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-lookup-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-lookup-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here are some limitations of the Lookup activity and suggested workarounds.

| Limitation | Workaround |
|---|---|
| The Lookup activity has a maximum of 5,000 rows, and a maximum size of 4 MB. | Design a two-level pipeline where the outer pipeline iterates over an inner pipeline, which retrieves data that doesn't exceed the maximum rows or size. |
| | |

## Related content

See other control flow activities supported by Azure Data Factory and Synapse pipelines: 

- [Execute Pipeline activity](<../control_flow_execute_pipeline_activity.md>)
- [ForEach activity](<../control_flow_for_each_activity/_index.md>)
- [GetMetadata activity](<../control_flow_get_metadata_activity/_index.md>)
- [Web activity](<../control_flow_web_activity/_index.md>)
