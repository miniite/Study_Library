---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_debug_mode/03_Data_preview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-debug-mode"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Mapping data flow Debug Mode - Data preview

[← Debug settings](<02_Debug_settings.md>) · [overview ↑](<_index.md>) · section 3/3 of [Mapping data flow Debug Mode](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Start an interactive debug session when building data flows with Azure Data Factory or Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-debug-mode](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-debug-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With debug on, the Data Preview tab lights up on the bottom panel. Without debug mode on, Data Flow shows you only the current metadata in and out of each of your transformations in the Inspect tab. The data preview will only query the number of rows that you have set as your limit in your debug settings. Select **Refresh** to update the data preview based on your current transformations. If your source data has changed, then select the Refresh > Refetch from source.

![Data preview](<../../_media/datapreview_d1724f.png>)

You can sort columns in data preview and rearrange columns using drag and drop. Additionally, there's an export button on the top of the data preview panel that you can use to export the preview data to a CSV file for offline data exploration. You can use this feature to export up to 1,000 rows of preview data.

> **Note**
> File sources only limit the rows that you see, not the rows being read. For very large datasets, it's recommended that you take a small portion of that file and use it for your testing. You can select a temporary file in Debug Settings for each source that is a file dataset type.

When running Data Flow in Debug Mode, your data won't be written to the Sink transform. A Debug session is intended to serve as a test harness for your transformations. Sinks aren't required during debug and are ignored in your data flow. If you wish to test writing the data in your Sink, execute the Data Flow from a pipeline and use the Debug execution from a pipeline.

Data Preview is a snapshot of your transformed data using row limits and data sampling from data frames in Spark memory. Therefore, the sink drivers aren't utilized or tested in this scenario.

> **Note**
> Data Preview displays time as per the browser's locale setting.

### Testing join conditions

When unit testing Joins, Exists, or Lookup transformations, make sure that you use a small set of known data for your test. You can use the Debug Settings option described previously to set a temporary file to use for your testing. This is needed because when limiting or sampling rows from a large dataset, you can't predict which rows and which keys are read into the flow for testing. The result is nondeterministic, meaning that your join conditions might fail.

### Quick actions

Once you see the data preview, you can generate a quick transformation to typecast, remove, or do a modification on a column. Select the column header and then select one of the options from the data preview toolbar.

![Screenshot shows the data preview toolbar with options: Typecast, Modify, Statistics, and Remove.](<../../_media/quick_actions1_5a4051.png>)

Once you select a modification, the data preview will immediately refresh. Select **Confirm** in the top-right corner to generate a new transformation.

![Screenshot shows the Confirm button.](<../../_media/quick_actions2_6160de.png>)

**Typecast** and **Modify** generates a Derived Column transformation and **Remove** generates a Select transformation.

![Screenshot shows Derived Column’s Settings.](<../../_media/quick_actions3_9b535e.png>)

> **Note**
> If you edit your Data Flow, you need to re-fetch the data preview before adding a quick transformation.

### Data profiling

Selecting a column in your data preview tab and clicking **Statistics** in the data preview toolbar pops up a chart on the far-right of your data grid with detailed statistics about each field. The service makes a determination base upon the data sampling of which type of chart to display. High-cardinality fields default to NULL/NOT NULL charts while categorical and numeric data that has low cardinality displays bar charts showing data value frequency. You also see max/len length of string fields, min/max values in numeric fields, standard dev, percentiles, counts, and average.

![Column statistics](<../../_media/stats_696bd6.png>)

## Related content

* Once you're finished building and debugging your data flow, [execute it from a pipeline.](<../control_flow_execute_data_flow_activity/_index.md>)
* When testing your pipeline with a data flow, use the pipeline [Debug run execution option.](<../../13_Authoring_Deployment_and_Scenarios/iterative_development_debugging.md>)
