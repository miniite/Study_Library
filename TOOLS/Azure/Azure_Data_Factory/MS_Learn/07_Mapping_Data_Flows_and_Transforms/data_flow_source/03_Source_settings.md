---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_source/03_Source_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-source"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Source transformation in mapping data flows - Source settings

[← Supported source types](<02_Supported_source_types.md>) · [Projection →](<04_Projection.md>) · section 3/4 of [Source transformation in mapping data flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to set up a source transformation in a mapping data flow in Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-source); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you've added a source, configure via the **Source settings** tab. Here you can pick or create the dataset your source points at. You can also select schema and sampling options for your data.

Development values for dataset parameters can be configured in [debug settings](<../concepts_data_flow_debug_mode/_index.md>). (Debug mode must be turned on.)

![Screenshot that shows the Source settings tab.](<../../_media/source_1_36320f.png>)

**Output stream name**: The name of the source transformation.

**Source type**: Choose whether you want to use an inline dataset or an existing dataset object.

**Test connection**: Test whether or not the data flow's Spark service can successfully connect to the linked service used in your source dataset. Debug mode must be on for this feature to be enabled.

**Schema drift**: [Schema drift](<../concepts_data_flow_schema_drift.md>) is the ability of the service to natively handle flexible schemas in your data flows without needing to explicitly define column changes.

* Select the **Allow schema drift** check box if the source columns change often. This setting allows all incoming source fields to flow through the transformations to the sink.

* Selecting **Infer drifted column types** instructs the service to detect and define data types for each new column discovered. With this feature turned off, all drifted columns are of type string.

**Validate schema:** If **Validate schema** is selected, the data flow fails to run if the incoming source data doesn't match the defined schema of the dataset.

**Skip line count**: The **Skip line count** field specifies how many lines to ignore at the beginning of the dataset.

**Sampling**: Enable **Sampling** to limit the number of rows from your source. Use this setting when you test or sample data from your source for debugging purposes. This is very useful when executing data flows in debug mode from a pipeline.

To validate your source is configured correctly, turn on debug mode and fetch a data preview. For more information, see [Debug mode](<../concepts_data_flow_debug_mode/_index.md>).

> **Note**
> When debug mode is turned on, the row limit configuration in debug settings overwrite the sampling setting in the source during data preview.

## Source options

The **Source options** tab contains settings specific to the connector and format chosen. For more information and examples, see the relevant [connector documentation](#supported-sources). This includes details like isolation level for those data sources that support it (like on-premises SQL Servers, Azure SQL Databases, and Azure SQL Managed instances), and other data source specific settings as well.
