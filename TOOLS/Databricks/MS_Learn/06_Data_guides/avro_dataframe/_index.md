---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/avro_dataframe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write streaming Avro data

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Apache Avro data in Apache Kafka as a source and sink for streaming data in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Apache Avro](https://avro.apache.org/) is a commonly used data serialization system in the streaming world. A typical solution is to put data in Avro format in Apache Kafka, metadata in [Confluent Schema Registry](https://docs.confluent.io/current/schema-registry/docs/index.html), and then run queries with a streaming framework that connects to both Kafka and Schema Registry.

Azure Databricks supports the `from_avro` and `to_avro` [functions](https://spark.apache.org/docs/latest/sql-data-sources-avro.html#to_avro-and-from_avro) to build streaming pipelines with Avro data in Kafka and metadata in Schema Registry. The function `to_avro` encodes a column as binary in Avro format and `from_avro` decodes Avro binary data into a column. Both functions transform one column to another column, and the input/output SQL data type can be a complex type or a primitive type.

Note

The `from_avro` and `to_avro` functions:

- Are available in [Python](https://spark.apache.org/docs/latest/sql-data-sources-avro.html#to_avro-and-from_avro), Scala, and Java.
- Can be passed to SQL functions in both batch and streaming queries.

Also see [Avro file data source](<../avro.md>). For a complete list of `from_avro` and `to_avro` options, see [Avro](<../../22_Apache_Spark/api_options/_index.md>).

## Sections (read in order)

1. [Manually specified schema example](<01_Manually_specified_schema_example.md>)
2. [Example with Schema Registry](<02_Example_with_Schema_Registry.md>)
3. [Authenticate to an external Confluent Schema Registry](<03_Authenticate_to_an_external_Conflu.md>)
4. [Use truststore and keystore files in Unity Catalog volumes](<04_Use_truststore_and_keystore_files.md>)
5. [Use schema evolution mode with `from_avro`](<05_Use_schema_evolution_mode_with_fro.md>)
6. [Example using schema evolution and setting parse mode](<06_Example_using_schema_evolution_and.md>)
