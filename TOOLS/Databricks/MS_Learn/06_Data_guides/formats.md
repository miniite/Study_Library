---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/formats"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data format options

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query/formats/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure Databricks to query data in the lakehouse and external systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/](https://learn.microsoft.com/en-us/azure/databricks/query/formats/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks has built-in keyword bindings for all of the data formats natively supported by Apache Spark. Azure Databricks uses Delta Lake as the default protocol for reading and writing data and tables, whereas Apache Spark uses Parquet. The following sections describe the options and configurations available when you query each data format on Azure Databricks.

Most formats support write compression via the `compression` option. For the supported values for each format, see [`DataFrameWriter` options](<../22_Apache_Spark/api_options/_index.md>). Azure Databricks can also directly read pre-compressed files in many formats, and you can [unzip compressed files](<unzip_files.md>) on Azure Databricks if necessary.

For more information about Apache Spark data sources, see [Generic Load/Save Functions](https://spark.apache.org/docs/latest/sql-data-sources-load-save-functions.html) and [Generic File Source Options](https://spark.apache.org/docs/latest/sql-data-sources-generic-options.html).

## Open table formats

Table formats that support ACID transactions, schema evolution, and interoperability across engines.

| Format | Description |
| --- | --- |
| [Delta Lake](<../21_Tables/delta/_index.md>) | The default format for reading and writing data and tables on Azure Databricks. |
| [Iceberg](<../21_Tables/iceberg/_index.md>) | Read and write Iceberg tables and interoperate with external Iceberg engines. |
| [OpenSharing](<opensharing.md>) | Read shared tables and data using the open sharing protocol. |

## Columnar formats

Binary columnar formats optimized for analytical read performance and compression.

| Format | Description |
| --- | --- |
| [Parquet](<parquet.md>) | The columnar format Apache Spark uses by default, with efficient compression and encoding. |
| [ORC](<orc.md>) | A columnar format with built-in compression and support for lightweight indexes. |

## Text-based formats

Human-readable formats for interchange, configuration, and records with flexible or evolving schemas.

| Format | Description |
| --- | --- |
| [JSON](<json.md>) | Read and write JSON files, including options for multiline records and schema inference. |
| [CSV](<csv/_index.md>) | Read and write delimited text files, with options for headers, delimiters, and malformed records. |
| [XML](<xml/_index.md>) | Read and write XML files by specifying the row tag and schema. |
| [Text](<text.md>) | Read and write plain text files one line or one file at a time. |

## Binary and specialized formats

Binary serialization formats and Azure Databricks-specific data sources.

| Format | Description |
| --- | --- |
| [Avro](<avro.md>) | Read and write Avro files and work with Avro-encoded payloads in streaming. |
| [MLflow experiment](<mlflow_experiment.md>) | Load MLflow experiment run data using the custom `mlflow-experiment` keyword. |

## Unstructured data

Formats and types for storing and processing documents, images, audio, and other unstructured files.

| Format | Description |
| --- | --- |
| [Work with unstructured data](<unstructured.md>) | Store, govern, and process unstructured data such as documents, images, and audio. |
| [Binary](<binary.md>) | Read files as raw binary records, including images and other unstructured data. |
| [Image](<image.md>) | Load image data for machine learning workloads. Databricks recommends loading images as `binary` data. |
| [FILE](<file/_index.md>) | Store a governed reference to an unstructured file instead of using `BINARY` or `STRING`. |
| [Ingest files as the FILE type](<file_60335b/_index.md>) | Ingest unstructured files into tables as `FILE` references using SQL, table-valued functions, and Auto Loader. |
| [Process files with UDFs](<file_udfs/_index.md>) | Read file bytes, extract image and video metadata, and generate derived files with UDFs. |
| [FILE functions quickstart](<sql_ref_file_functions_quickstart.md>) | Get started with the `FILE` type and its functions in Databricks SQL and Databricks Runtime. |

## Semi-structured data

Patterns and functions for working with nested and semi-structured data in the lakehouse.

| Format | Description |
| --- | --- |
| [Model semi-structured data](<semi_structured.md>) | Choose between Variant, JSON strings, structs, and maps for storing semi-structured data. |
| [Variant](<variant/_index.md>) | Store semi-structured data using the `VARIANT` type for optimized reads and writes. |
| [Transform complex data types](<complex_types.md>) | Work with structs, arrays, and maps in Apache Spark. |
| [Higher-order functions](<higher_order_functions.md>) | Transform arrays and maps using built-in higher-order functions. |
