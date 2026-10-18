---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/avro_dataframe/05_Use_schema_evolution_mode_with_fro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write streaming Avro data - Use schema evolution mode with `from_avro`

[← Use truststore and keystore files in Unity Catalog volumes](<04_Use_truststore_and_keystore_files.md>) · [Example using schema evolution and setting parse mode →](<06_Example_using_schema_evolution_and.md>) · section 5/6 of [Read and write streaming Avro data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use Apache Avro data in Apache Kafka as a source and sink for streaming data in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Databricks Runtime 14.2 and above, you can use schema evolution mode with `from_avro`. Enabling schema evolution mode causes the job to throw an `UnknownFieldException` after detecting schema evolution. Databricks recommends configuring jobs with schema evolution mode to automatically restart on task failure. See [Production considerations for Structured Streaming](<../../07_Data_Engineering/production_5d6866/_index.md>).

Schema evolution is useful if you expect the schema of your source data to evolve over time and ingest all fields from your data source. If your queries already explicitly specify which fields to query in your data source, added fields are ignored regardless of schema evolution.

Use the `avroSchemaEvolutionMode` option to enable schema evolution. The following table describes the options for schema evolution mode:

| Option | Behavior |
| --- | --- |
| `none` | **Default**. Ignores schema evolution and the job continues. |
| `restart` | Throws an `UnknownFieldException` when detecting schema evolution. Requires a job restart. |

Note

You can change this configuration between streaming jobs and reuse the same checkpoint. Disabling schema evolution can result in dropped columns.

## Configure the parse mode

You can configure the parse mode to determine whether you want to fail or emit null records when schema evolution mode is disabled and the schema evolves in a non-backward compatible way. With default settings, `from_avro` fails when it observes incompatible schema changes.

Use the `mode` option to specify parse mode. The following table describes the option for parse mode:

| Option | Behavior |
| --- | --- |
| `FAILFAST` | **Default**. A parsing error throws a `SparkException` with an `errorClass` of `MALFORMED_AVRO_MESSAGE`. |
| `PERMISSIVE` | A parsing error is ignored and a null record is emitted. |

Note

With schema evolution enabled, `FAILFAST` only throws exceptions if a record is corrupted.
