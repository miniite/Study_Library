---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/protocol_buffers/01_Prerequisites_Function_syntax"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write protocol buffers - Prerequisites + Function syntax

[← overview](<_index.md>) · [Options →](<02_Options.md>) · section 1/3 of [Read and write protocol buffers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use to\_protobuf and from\_protobuf functions in Structured Streaming processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Protobuf functions require Databricks Runtime 12.2 LTS and above.

Use `from_protobuf` to cast a binary column to a struct, and `to_protobuf` to cast a struct column to binary. You must provide either a descriptor file identified by the `descFilePath` argument or a schema registry specified with the `options` argument. For a complete list of options, see [Protobuf](<../../22_Apache_Spark/api_options/_index.md>).

### Python

```python
from_protobuf(data: 'ColumnOrName', messageName: Optional[str] = None, descFilePath: Optional[str] = None, options: Optional[Dict[str, str]] = None)

to_protobuf(data: 'ColumnOrName', messageName: Optional[str] = None, descFilePath: Optional[str] = None, options: Optional[Dict[str, str]] = None)
```

### Scala

```scala
// While using with Schema registry:
from_protobuf(data: Column, options: Map[String, String])

// Or with Protobuf descriptor file:
from_protobuf(data: Column, messageName: String, descFilePath: String, options: Map[String, String])

// While using with Schema registry:
to_protobuf(data: Column, options: Map[String, String])

// Or with Protobuf descriptor file:
to_protobuf(data: Column, messageName: String, descFilePath: String, options: Map[String, String])
```
