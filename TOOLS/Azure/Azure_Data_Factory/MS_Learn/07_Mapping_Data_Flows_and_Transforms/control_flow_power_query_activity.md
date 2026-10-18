---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/control_flow_power_query_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-power-query-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Power Query activity in Azure Data Factory

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-power-query-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Power Query activity for data wrangling features in a Data Factory pipeline
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-power-query-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-power-query-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Power Query activity allows you to build and execute Power Query mash-ups to execute data wrangling at scale in a Data Factory pipeline. You can create a new Power Query mash-up from the New resources menu option or by adding a Power Activity to your pipeline.

![Diagram that shows the General tab of the Power Query activity.](<../_media/power_query_activity_1_a5db85.png>)

You can work directly inside of the Power Query mash-up editor to perform interactive data exploration and then save your work. Once complete, you can take your Power Query activity and add it to a pipeline. Azure Data Factory will automatically scale it out and operationalize your data wrangling using Azure Data Factory's data flow Spark environment.

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=a7e9315d-4903-40c1-a759-d6fbd40813de]

## Create a Power Query activity with UI

To use a Power Query activity in a pipeline, complete the following steps:

1. Search for _Power Query_ in the pipeline Activities pane, and drag a Power Query activity to the pipeline canvas.
1. Select the new Power Query activity on the canvas if it isn't already selected, and its  **Settings** tab, to edit its details.

   ![Shows the UI for the &nbsp;Settings&nbsp; tab of a Power Query activity.](<../_media/power_query_activity_settings_750b71.png>)

1. Select an existing Power Query and select Open, or select the New button to create a new Power Query, opening the Power Query editor.
  
1. Select an existing dataset or select New to define a new one. Use the rich features of Power Query directly within the pipeline editing experience to transform the dataset however you require. You can add multiple queries from multiple datasets in the editor and use them subsequently.

   ![Shows the Power Query editor.](<../_media/power_query_editor_ec615a.png>)

1. After defining one or more Power Queries in the prior step, you can also designate sink locations for any/all/none of them, on the Sink tab for the Power Query activity. 

   ![Shows the Sink tab of the Power Query activity.](<../_media/power_query_activity_sink_4c201a.png>)

1. You can also use the output of your Power Query activity as inputs to other activities. Here's an example of a For Each activity that references the output of the previously defined Power Query for its Items property. Its Items support dynamic content, where you can reference any outputs from the Power Query used as its input.

   ![Shows the ForEach Activity's Settings tab with &nbsp;Add dynamic content&nbsp; link for the Items property.](<../_media/for_each_activity_using_power_query_outp_f125f4.png>)

1. Any activity outputs are displayed and can be used when defining your dynamic content by selecting them in the **Pipeline expression builder** pane.

   ![Shows the &nbsp;Add dynamic content&nbsp; pane referencing the Power Query defined above.](<../_media/using_power_query_output_in_dynamic_cont_52fb7a.png>)

## Translation to data flow script

To achieve scale with your Power Query activity, Azure Data Factory translates your ```M``` script into a data flow script so that you can execute your Power Query at scale using the Azure Data Factory data flow Spark environment. Author your wrangling data flow using code-free data preparation. For the list of available functions, see [transformation functions](<wrangling_functions/_index.md>).

## Settings

* Power Query: Choose an existing Power Query to execute or create a new one.
* Run on Azure IR: Choose and existing Azure Integration Runtime to define the compute environment for your Power Query, or create a new one.
* Compute type: If you choose the default auto resolve integration runtime, then you can select the compute type to apply to the Spark cluster compute for your Power Query execution.
* Core count: If you choose the default auto resolve integration runtime, then you can select the number of cores to apply to the Spark cluster compute for your Power Query execution.

## Sink

Choose the dataset you wish to use for landing your transformed data once the Power Query M script has been executed on Spark. For more details on configuring sinks, visit the documentation for [data flow sinks](<data_flow_sink/_index.md>).

You have the option to sink your output to multiple destinations. Select the plus (+) button to add more sinks to your query. You can also direct each individual query output from your wrangling Power Query activity to different destinations.

![Screenshot that shows Power Query multiple sinks.](<../_media/pq_multi_output_688f60.png>)

## Mapping

In the Mapping tab, you can configure column mapping from the output of your Power Query activity to the target schema of your chosen sink. Read more about column mapping from the [data flow sink mapping documentation](<data_flow_sink/04_Cache_sink.md#field-mapping>).

## Related content

Learn more about data wrangling concepts using [Power Query in Azure Data Factory](<../03_Tutorials/wrangling_tutorial.md>)
