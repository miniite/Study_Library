---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_surrogate_key"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-surrogate-key"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Surrogate key transformation in mapping data flow

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-surrogate-key)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the mapping data flow Surrogate Key Transformation to generate sequential key values in Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-surrogate-key](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-surrogate-key); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

> **Tip**
>  For the equivalent transformation (**Index column**) in Dataflow Gen2, see [A guide to Dataflow Gen2 for mapping data flow users](https://learn.microsoft.com/en-us/fabric/data-factory/guide-to-dataflows-for-mapping-data-flow-users).

Use the surrogate key transformation to add an incrementing key value to each row of data. This is useful when designing dimension tables in a star schema analytical data model. In a star schema, each member in your dimension tables requires a unique key that is a non-business key.

## Configuration

![Surrogate Key Transform](<../_media/surrogate_6f75d8.png>)

**Key column:** The name of the generated surrogate key column.

**Start value:** The lowest key value that is generated.

## Increment keys from existing sources

To start your sequence from a value that exists in a source, we recommend using a cache sink to save that value and use a derived column transformation to add the two values together. Use a cached lookup to get the output and append it to the generated key. For more information, learn about [cache sinks](<data_flow_sink/04_Cache_sink.md#cache-sink>) and [cached lookups](<concepts_data_flow_expression_builder/02_Expression_elements.md#cached-lookup>).

![Surrogate Key lookup](<../_media/cached_lookup_example_a6ac4d.png>)

### Increment from existing maximum value

To seed the key value with the previous max, there are two techniques that you can use based on where your source data is.

#### Database sources

Use a SQL query option to select MAX() from your source. For example, `Select MAX(<surrogateKeyName>) as maxval from <sourceTable>`.

![Surrogate Key Query](<../_media/surrogate_key_max_database_1c1c8e.png>)

#### File sources

If your previous max value is in a file, use the `max()` function in the aggregate transformation to get the previous max value:

![Surrogate Key File](<../_media/surrogate_key_max_file_8f5d0e.png>)

In both cases, you'll need to write to a cache sink and lookup the value. 

## Data flow script

### Syntax

```
<incomingStream> 
    keyGenerate(
        output(<surrogateColumnName> as long),
        startAt: <number>L
    ) ~> <surrogateKeyTransformationName>
```

### Example

![Surrogate Key Transform](<../_media/surrogate_6f75d8.png>)

The data flow script for the above surrogate key configuration is in the code snippet below.

```
AggregateDayStats
    keyGenerate(
        output(key as long),
        startAt: 1L
    ) ~> SurrogateKey1
```

## Related content

These examples use the [Join](<data_flow_join.md>) and [Derived Column](<data_flow_derived_column.md>) transformations.
