---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_derived_column"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-derived-column"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Derived column transformation in mapping data flow

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-derived-column)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to transform data at scale in Azure Data Factory and Azure Synapse Analytics with the mapping data flow Derived Column transformation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-derived-column](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-derived-column); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

> **Tip**
>  For the equivalent transformation (**Custom column**) in Dataflow Gen2, see [A guide to Dataflow Gen2 for mapping data flow users](https://learn.microsoft.com/en-us/fabric/data-factory/guide-to-dataflows-for-mapping-data-flow-users).

Use the derived column transformation to generate new columns in your data flow or to modify existing fields.

## Create and update columns

When creating a derived column, you can either generate a new column or update an existing one. In the **Column** textbox, enter in the column you're creating. To override an existing column in your schema, you can use the column dropdown. To build the derived column's expression, select on the **Enter expression** textbox. You can either start typing your expression or open up the expression builder to construct your logic.

![Derived column settings](<../_media/create_derive_column_a8bd19.png>)

To add more derived columns, select on **Add** above the column list or the plus icon next to an existing derived column. Choose either **Add column** or **Add column pattern**.

![New derived column selection](<../_media/add_derived_column_79740f.png>)

### Column patterns

In cases where your schema isn't explicitly defined or if you want to update a set of columns in bulk, you'll want to create column patterns. Column patterns allow for you to match columns using rules based upon the column metadata and create derived columns for each matched column. For more information, learn [how to build column patterns](<concepts_data_flow_column_pattern.md#column-patterns-in-derived-column-and-aggregate>) in the derived column transformation.

![Column patterns](<../_media/column_pattern_derive_307e3b.png>)

## Building schemas using the expression builder

When using the mapping data flow [expression builder](<concepts_data_flow_expression_builder/_index.md>), you can create, edit, and manage your derived columns in the **Derived Columns** section. All columns that are created or changed in the transformation are listed. Interactively choose which column or pattern you're editing by selecting the column name. To add another column, select **Create new** and choose whether you wish to add a single column or a pattern.

![Create new column](<../_media/derive_add_column_42d434.png>)

When working with complex columns, you can create subcolumns. To do this, select the plus icon next to any column and select **Add subcolumn**. For more information on handling complex types in data flow, see [JSON handling in mapping data flow](<../05_Connectors_and_Data_Movement/format_json/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>).

![Add subcolumn](<../_media/derive_add_subcolumn_b4f004.png>)

For more information on handling complex types in data flow, see [JSON handling in mapping data flow](<../05_Connectors_and_Data_Movement/format_json/03_Mapping_data_flow_properties.md#mapping-data-flow-properties>).

![Add complex column](<../_media/derive_complex_column_2d6a33.png>)

## Data flow script

### Syntax

```
<incomingStream>
    derive(
           <columnName1> = <expression1>,
           <columnName2> = <expression2>,
           each(
                match(matchExpression),
                <metadataColumn1> = <metadataExpression1>,
                <metadataColumn2> = <metadataExpression2>
               )
          ) ~> <deriveTransformationName>
```

### Example

The below example is a derived column named `CleanData` that takes an incoming stream `MoviesYear` and creates two derived columns. The first derived column replaces column `Rating` with Rating's value as an integer type. The second derived column is a pattern that matches each column whose name starts with 'movies'. For each matched column, it creates a column `movie` that's equal to the value of the matched column prefixed with 'movie_'. 

In the UI, this transformation looks like the below image:

![Derive example](<../_media/derive_script_ea9082.png>)

The data flow script for this transformation is in the snippet below:

```
MoviesYear derive(
                Rating = toInteger(Rating),
		        each(
                    match(startsWith(name,'movies')),
                    'movie' = 'movie_' + toString($$)
                )
            ) ~> CleanData
```

## Related content

- Learn more about the [Mapping Data Flow expression language](<data_transformation_functions.md>).
