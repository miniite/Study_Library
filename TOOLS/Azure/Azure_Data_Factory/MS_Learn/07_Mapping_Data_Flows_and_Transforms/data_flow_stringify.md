---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_stringify"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-stringify"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Stringify transformation in mapping data flow

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-stringify)

<!-- explainer:start -->
> **From Microsoft Learn** - Stringify complex data types
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-stringify](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-stringify); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
>  The Stringify transformation isn't currently supported in Dataflow Gen2. For a list of supported transformations and their equivalents, see [A guide to Dataflow Gen2 for mapping data flow users](https://learn.microsoft.com/en-us/fabric/data-factory/guide-to-dataflows-for-mapping-data-flow-users).

Use the stringify transformation to turn complex data types into strings. Transforming data types to strings can be useful when you need to store or send column data as a single string entity that might originate as a structure, map, or array type.

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=811ea298-48a2-4757-be16-8cfaef79a8b3]

## Configuration

In the stringify transformation configuration panel, you'll first pick the type of data contained in the columns that you wish to parse inline. The stringify transformation also contains the following configuration settings.

![Stringify settings](<../_media/stringify_1e756e.png>)

### Column

Similar to derived columns and aggregates, the column dropdown is where you either modify an exiting column by selecting it from the drop-down picker. Or you can type in the name of a new column here. ADF stores the stringified source data in this column. In most cases, you'll want to define a new column that stringifies the incoming complex field type.

### Expression

Use the expression builder to set the source complex field that is to be stringified. This can be as simple as just selecting the source column with the self-contained data that you wish to stringify, or you can create complex expressions to parse.

![Stringify expressions](<../_media/stringify_2_87174c.png>)

#### Example expression

In this example, ```body.properties.periods``` is an array inside a structure returned from a REST source.

```
body.properties.periods
```

## Data flow script

```
stringify(mydata = body.properties.periods ? string,
	format: 'json') ~> Stringify1
```

## Related content

* Use the [Flatten transformation](<data_flow_flatten.md>) to pivot rows to columns.
* Use the [Parse transformation](<data_flow_parse.md>) to convert complex embedded types to separate columns.
* Use the [Derived column transformation](<data_flow_derived_column.md>) to pivot columns to rows.
