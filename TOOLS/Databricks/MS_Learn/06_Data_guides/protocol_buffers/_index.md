---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/protocol_buffers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write protocol buffers

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use to\_protobuf and from\_protobuf functions in Structured Streaming processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Protocol Buffers](https://protobuf.dev/) (protobuf) is a language-neutral binary serialization format developed by Google. Azure Databricks users most commonly encounter it when processing binary-encoded records from event streaming systems such as Apache Kafka. Azure Databricks supports reading and writing protobuf data with Apache Spark through the `from_protobuf` and `to_protobuf` functions, which convert between binary protobuf and Spark SQL struct types for both streaming and batch workloads.

## Sections (read in order)

1. [Prerequisites + Function syntax](<01_Prerequisites_Function_syntax.md>)
2. [Options](<02_Options.md>)
3. [Usage](<03_Usage.md>)
