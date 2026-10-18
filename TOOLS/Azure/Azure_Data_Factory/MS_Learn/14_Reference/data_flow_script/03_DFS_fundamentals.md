---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/14_Reference/data_flow_script/03_DFS_fundamentals"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/14_Reference"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-script"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data flow script (DFS) - DFS fundamentals

[← How to add transforms](<02_How_to_add_transforms.md>) · [Script snippets →](<04_Script_snippets.md>) · section 3/4 of [Data flow script (DFS)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Overview of Data Factory's data flow script code-behind language
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-script](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-script); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The DFS is composed of a series of connected transformations, including sources, sinks, and various others which can add new columns, filter data, join data, and much more. Usually, the script will start with one or more sources followed by many transformations and ending with one or more sinks.

Sources all have the same basic construction:
```
source(
  source properties
) ~> source_name
```

For instance, a simple source with three columns (movieId, title, genres) would be:
```
source(output(
        movieId as string,
        title as string,
        genres as string
    ),
    allowSchemaDrift: true,
    validateSchema: false) ~> source1
```

All transformations other than sources have the same basic construction:
```
name_of_incoming_stream transformation_type(
  properties
) ~> new_stream_name
```

For example, a simple derive transformation that takes a column (title) and overwrites it with an uppercase version would be as follows:
```
source1 derive(
  title = upper(title)
) ~> derive1
```

And a sink with no schema would be:
```
derive1 sink(allowSchemaDrift: true,
    validateSchema: false) ~> sink1
```
