---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/protocol_buffers/02_Options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write protocol buffers - Options

[← Prerequisites + Function syntax](<01_Prerequisites_Function_syntax.md>) · [Usage →](<03_Usage.md>) · section 2/3 of [Read and write protocol buffers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use to\_protobuf and from\_protobuf functions in Structured Streaming processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/protocol-buffers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pass options to `from_protobuf` and `to_protobuf` using the `options` argument. For a complete list of supported options, see [Protobuf](<../../22_Apache_Spark/api_options/_index.md>).

### Schema Registry options

The following options are specific to schema registry usage and are not covered in the general options reference.

| Option | Required | Default | Description |
| --- | --- | --- | --- |
| `schema.registry.schema.evolution.mode` | No | `"restart"` | How schema changes are handled when a newer schema-id is detected in an incoming record. `"restart"` terminates the query with an `UnknownFieldException`; configure jobs to restart on failure to pick up changes. `"none"` ignores schema-id changes and parses newer records with the original schema. |
| `confluent.schema.registry.<option>` | No | — | Pass any [Confluent Schema Registry client](https://docs.confluent.io/platform/current/schema-registry/develop/using.html) option using the prefix `"confluent.schema.registry"`. For example, set `"confluent.schema.registry.basic.auth.credentials.source"` to `"USER_INFO"` and `"confluent.schema.registry.basic.auth.user.info"` to `"<KEY>:<SECRET>"` to configure basic auth. |
