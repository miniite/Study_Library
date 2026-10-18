---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_expression_builder/01_Open_Expression_Builder"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-expression-builder"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build expressions in mapping data flow - Open Expression Builder

[← overview](<_index.md>) · [Expression elements →](<02_Expression_elements.md>) · section 1/4 of [Build expressions in mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Build expressions by using Expression Builder in mapping data flows in Azure Data Factory and Azure Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-expression-builder](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-expression-builder); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are multiple entry points to opening the expression builder. These are all dependent on the specific context of the data flow transformation. The most common use case is in transformations like [derived column](<../data_flow_derived_column.md>) and [aggregate](<../data_flow_aggregate.md>) where users create or update columns using the data flow expression language. The expression builder can be opened by selecting **Open expression builder** above the list of columns. You can also select a column context and open the expression builder directly to that expression.

![Open Expression Builder derive](<../../_media/open_expression_builder_derive_3309c1.png>)

In some transformations like [filter](<../data_flow_filter.md>), clicking on a blue expression text box opens the expression builder. 

![Blue expression box](<../../_media/expressionbox_a08ff7.png>)

When you reference columns in a matching or group-by condition, an expression can extract values from columns. To create an expression, select **Computed column**.

![Computed column option](<../../_media/computedcolumn_38b5bd.png>)

In cases where an expression or a literal value are valid inputs, select **Add dynamic content** to build an expression that evaluates to a literal value.

![Add dynamic content option](<../../_media/add_dynamic_content_d707ad.png>)
