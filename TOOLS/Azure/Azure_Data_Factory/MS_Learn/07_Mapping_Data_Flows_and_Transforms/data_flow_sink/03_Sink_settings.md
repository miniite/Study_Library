---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_sink/03_Sink_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-sink"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sink transformation in mapping data flow - Sink settings

[← Supported sink types](<02_Supported_sink_types.md>) · [Cache sink →](<04_Cache_sink.md>) · section 3/6 of [Sink transformation in mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to configure a sink transformation in mapping data flow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-sink](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-sink); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you've added a sink, configure via the **Sink** tab. Here you can pick or create the dataset your sink writes to. Development values for dataset parameters can be configured in [Debug settings](<../concepts_data_flow_debug_mode/_index.md>). (Debug mode must be turned on.)

The following video explains a number of different sink options for text-delimited file types.

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=f6b52fbb-e98b-4fa1-b872-a0278ed02227]

![Screenshot that shows Sink settings.](<../../_media/sink_settings_517bb0.png>)

**Schema drift**: [Schema drift](<../concepts_data_flow_schema_drift.md>) is the ability of the service to natively handle flexible schemas in your data flows without needing to explicitly define column changes. Enable **Allow schema drift** to write additional columns on top of what's defined in the sink data schema.

**Validate schema**: If validate schema is selected, the data flow will fail if any column in sink projection isn't found in the sink store, or if the data types don't match. Use this setting to enforce that the sink schema meets the contract of your defined projection. It's useful in database sink scenarios to signal that column names or types have changed.
