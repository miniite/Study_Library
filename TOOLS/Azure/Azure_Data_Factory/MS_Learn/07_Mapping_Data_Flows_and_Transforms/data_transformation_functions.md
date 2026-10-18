---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_transformation_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-transformation-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data transformation expressions in mapping data flows

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-transformation-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about data transformation functions in mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-transformation-functions](https://learn.microsoft.com/en-us/azure/data-factory/data-transformation-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

By using data transformation expressions in Azure Data Factory and Azure Synapse Analytics, you can transform expressions in many ways. They're a powerful tool that you can use to customize the behavior of your pipelines in almost every setting and property. You can use them anywhere you find a text field that shows the **Add dynamic content** or **Open expression builder** links within your pipeline.

## Transformation expression function list

The following articles provide details about expressions and functions supported by Azure Data Factory and Azure Synapse Analytics in mapping data flows:

- [Aggregate functions](<data_flow_aggregate_functions.md>)
- [Array functions](<data_flow_array_functions.md>)
- [Cached lookup functions](<data_flow_cached_lookup_functions.md>)
- [Conversion functions](<data_flow_conversion_functions.md>)
- [Date and time functions](<data_flow_date_time_functions.md>)
- [Expression functions](<data_flow_expression_functions.md>)
- [Map functions](<data_flow_map_functions.md>)
- [Metafunctions](<data_flow_metafunctions.md>)
- [Window functions](<data_flow_window_functions.md>)

For details about the use of each function in a comprehensive alphabetical list, refer to [Usage details of all data transformation expressions](<data_flow_expressions_usage/_index.md>).

## Related content

- [Learn how to use Expression Builder](<concepts_data_flow_expression_builder/_index.md>)
