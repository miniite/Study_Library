---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Mapping data flows in Azure Data Factory

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - An overview of mapping data flows in Azure Data Factory
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-overview](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> - To compare mapping data flow transformations to their Dataflow Gen2 equivalents, see [A guide to Dataflow Gen2 for mapping data flow users](https://learn.microsoft.com/en-us/fabric/data-factory/guide-to-dataflows-for-mapping-data-flow-users).
> - For data transformations in Microsoft Fabric, see [Dataflow Gen2 overview](https://learn.microsoft.com/en-us/fabric/data-factory/dataflows-gen2-overview).

## What are mapping data flows?

Mapping data flows are visually designed data transformations in Azure Data Factory. Data flows allow data engineers to develop data transformation logic without writing code. The resulting data flows are executed as activities within Azure Data Factory pipelines that use scaled-out Apache Spark clusters. Data flow activities can be operationalized using existing Azure Data Factory scheduling, control, flow, and monitoring capabilities.

Mapping data flows provide an entirely visual experience with no coding required. Your data flows run on ADF-managed execution clusters for scaled-out data processing. Azure Data Factory handles all the code translation, path optimization, and execution of your data flow jobs.

## Getting started

Data flows are created from the factory resources pane like pipelines and datasets. To create a data flow, select the plus sign next to **Factory Resources**, and then select **Data Flow**. 

![Screenshot showing a new data flow.](<../_media/new_data_flow_aff19e.png>)
This action takes you to the data flow canvas, where you can create your transformation logic. Select **Add source** to start configuring your source transformation. For more information, see [Source transformation](<data_flow_source/_index.md>).

## Authoring data flows

Mapping data flow has a unique authoring canvas designed to make building transformation logic easy. The data flow canvas is separated into three parts: the top bar, the graph, and the configuration panel. 

![Screenshot shows the data flow canvas with top bar, graph, and configuration panel labeled.](<../_media/canvas_1_2acc89.png>)

### Graph

The graph displays the transformation stream. It shows the lineage of source data as it flows into one or more sinks. Sinks can be any data source destinations where you want to move the results of your transformed data. To add a new source, select **Add source**. To add a new transformation, select the plus sign on the lower right of an existing transformation. Learn more on how to [manage the data flow graph](<concepts_data_flow_manage_graph.md>).

![Screenshot shows the graph part of the canvas with a Search text box.](<../_media/canvas_2_8b8a7c.png>)

### Configuration panel

The configuration panel shows the settings specific to the currently selected transformation. If no transformation is selected, it shows the data flow. In the overall data flow configuration, you can add parameters via the **Parameters** tab. For more information, see [Mapping data flow parameters](<../06_Control_Flow_Parameters_and_Triggers/parameters_data_flow.md>).

Each transformation contains at least four configuration tabs.

#### Transformation settings

The first tab in each transformation's configuration pane contains the settings specific to that transformation. For more information, see that transformation's documentation page.

![Screenshot showing the source settings tab.](<../_media/source_1_e746ac.png>)
#### Optimize

The **Optimize** tab contains settings to configure partitioning schemes. To learn more about how to optimize your data flows, see the [mapping data flow performance guide](<concepts_data_flow_performance.md>).

![Screenshot shows the Optimize tab, which includes Partition option, Partition type, and Number of partitions.](<../_media/optimize_03d933.png>)
#### Inspect

The **Inspect** tab provides a view into the metadata of the data stream that you're transforming. You can see column counts, the columns changed, the columns added, data types, the column order, and column references. **Inspect** is a read-only view of your metadata. You don't need to have debug mode enabled to see metadata in the **Inspect** pane.

![Inspect](<../_media/inspect1_e3dfbd.png>)

As you change the shape of your data through transformations, you can see the metadata changes flow in the **Inspect** pane. If there isn't a defined schema in your source transformation, then metadata isn't visible in the **Inspect** pane. Lack of metadata is common in schema drift scenarios.

#### Data preview

If debug mode is on, the **Data Preview** tab gives you an interactive snapshot of the data at each transform. For more information, see [Data preview in debug mode](<concepts_data_flow_debug_mode/03_Data_preview.md#data-preview>).

### Top bar

The top bar contains actions that affect the whole data flow, like saving and validation. You can view the underlying JSON code and data flow script of your transformation logic as well. For more information, learn about the [data flow script](<../14_Reference/data_flow_script/_index.md>).

## Available transformations

View the [mapping data flow transformation overview](<data_flow_transformation_overview.md>) to get a list of available transformations.

## Data flow data types

* array
* binary
* boolean
* complex
* decimal (includes precision)
* date
* float
* integer
* long
* map
* short
* string
* timestamp

## Data flow activity

Mapping data flows are operationalized within ADF pipelines using the [data flow activity](<control_flow_execute_data_flow_activity/_index.md>). All a user has to do is specify which integration runtime to use and pass in parameter values. For more information, learn about the [Azure integration runtime](<../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/02_Azure_integration_runtime.md#azure-integration-runtime>).

## Debug mode

Debug mode allows you to interactively see the results of each transformation step while you build and debug your data flows. The debug session can be used both when building your data flow logic and when running pipeline debug runs with data flow activities. To learn more, see the [debug mode documentation](<concepts_data_flow_debug_mode/_index.md>).

## Monitoring data flows

Mapping data flow integrates with existing Azure Data Factory monitoring capabilities. To learn how to understand data flow monitoring output, see [monitoring mapping data flows](<concepts_data_flow_monitoring.md>).

The Azure Data Factory team has created a [performance tuning guide](<concepts_data_flow_performance.md>) to help you optimize the execution time of your data flows after building your business logic.

## Related content

* Learn how to create a [source transformation](<data_flow_source/_index.md>).
* Learn how to build your data flows in [debug mode](<concepts_data_flow_debug_mode/_index.md>).
