---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/63_pipeline_pipeline_ingestion_defini"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - pipeline - pipeline.ingestion\_definition

[← pipeline - pipeline.filters](<62_pipeline_pipeline_filters.md>) · [pipeline - pipeline.libraries →](<64_pipeline_pipeline_libraries.md>) · section 63/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 63/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Configuration for a managed ingestion pipeline. These settings cannot be used with the `libraries`, `schema`, `target`, or `catalog` settings.

| Key | Type | Description |
| --- | --- | --- |
| `connection_name` | String | The name of the connection to use for ingestion. To create connections programmatically for connectors that support API-only authentication, use `databricks connections create` in a pre-deploy script or job task. See [Deployment](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/#deployment). |
| `connector_type` | String | Optional. Connector type for sources. Valid values are `CDC` and `QUERY_BASED`. *Added in Databricks CLI version 0.296.0* |
| `data_staging_options` | Map | Optional. Location of staged data storage. This is required for migration from a CDC managed ingestion pipeline with a gateway pipeline to a combined CDC managed ingestion pipeline. If not specified, the volume for staged data is created in the catalog and schema/target specified in the top-level pipeline definition. *Added in Databricks CLI version 0.296.0* |
| `full_refresh_window` | Map | Optional. A window that specifies a set of time ranges for snapshot queries in CDC. |
| `ingest_from_uc_foreign_catalog` | Boolean | Immutable. If set to true, the pipeline will ingest tables from the Unity Catalog foreign catalogs directly without the need to specify a Unity Catalog connection or ingestion gateway. The `source_catalog` fields in objects of IngestionConfig are interpreted as the Unity Catalog foreign catalogs to ingest from. *Added in Databricks CLI version 0.279.0* |
| `ingestion_gateway_id` | String | The ID of the ingestion gateway. |
| `objects` | Sequence | Required. Settings specifying tables to replicate and the destination for the replicated tables. Each object can be a [SchemaSpec](#pipeline-ingestion_definition-schemaspec), [TableSpec](#pipeline-ingestion_definition-tablespec), or [ReportSpec](#pipeline-ingestion_definition-reportspec). |
| `source_type` | String | Required when using `source_configurations`. Specifies the connector type (for example, `POSTGRESQL`, `MYSQL`). |
| `source_configurations` | Sequence | Catalog-level source configuration parameters. When using this field, you must also specify `source_type`. See [source\_configurations](#pipeline-ingestion_definition-source_configurations). |
| `table_configuration` | Map | Configuration for the ingestion tables. See [table\_configuration](#pipeline-ingestion_definition-table_configuration). |

#### SchemaSpec

**`Type: Map`**

Schema object specification for ingesting all tables from a schema.

| Key | Type | Description |
| --- | --- | --- |
| `source_schema` | String | The name of the source schema to ingest. |
| `destination_catalog` | String | The name of the destination catalog in Unity Catalog. |
| `destination_schema` | String | The name of the destination schema in Unity Catalog. |
| `table_configuration` | Map | Configuration to apply to all tables in this schema. See [pipeline.ingestion\_definition.table\_configuration](#pipeline-ingestion_definition-table_configuration). |

#### TableSpec

**`Type: Map`**

Table object specification for ingesting a specific table.

| Key | Type | Description |
| --- | --- | --- |
| `source_schema` | String | The name of the source schema containing the table. |
| `source_table` | String | The name of the source table to ingest. |
| `destination_catalog` | String | The name of the destination catalog in Unity Catalog. |
| `destination_schema` | String | The name of the destination schema in Unity Catalog. |
| `destination_table` | String | The name of the destination table in Unity Catalog. |
| `table_configuration` | Map | Configuration for this specific table. See [pipeline.ingestion\_definition.table\_configuration](#pipeline-ingestion_definition-table_configuration). |

#### ReportSpec

**`Type: Map`**

Report object specification for ingesting analytics reports.

| Key | Type | Description |
| --- | --- | --- |
| `source_url` | String | The URL of the source report. |
| `source_report` | String | The name or identifier of the source report. |
| `destination_catalog` | String | The name of the destination catalog in Unity Catalog. |
| `destination_schema` | String | The name of the destination schema in Unity Catalog. |
| `destination_table` | String | The name of the destination table for the report data. |
| `table_configuration` | Map | Configuration for the report table. See [pipeline.ingestion\_definition.table\_configuration](#pipeline-ingestion_definition-table_configuration). |

#### pipeline.ingestion\_definition.source\_configurations

**`Type: Sequence`**

Configuration for source. Each element in the sequence is a Map containing catalog-level configuration.

| Key | Type | Description |
| --- | --- | --- |
| `catalog` | Map | Catalog-level source configuration parameters. See [catalog](#pipeline-ingestion_definition-source_configurations-catalog). |

##### pipeline.ingestion\_definition.source\_configurations.catalog

**`Type: Map`**

Catalog-level source configuration parameters

| Key | Type | Description |
| --- | --- | --- |
| `postgres` | Map | Postgres-specific catalog-level configuration parameters. Contains one `slot_config` key that is a `Map` representing the Postgres slot configuration to use for logical replication. |
| `source_catalog` | String | The source catalog name. |

#### pipeline.ingestion\_definition.table\_configuration

**`Type: Map`**

Configuration options for ingestion tables.

| Key | Type | Description |
| --- | --- | --- |
| `exclude_columns` | Sequence | A list of column names to be excluded for the ingestion. When not specified, `include_columns` fully controls what columns to be ingested. When specified, all other columns including future ones will be automatically included for ingestion. This field in mutually exclusive with `include_columns`. |
| `include_columns` | Sequence | A list of column names to be included for the ingestion. When not specified, all columns except ones in `exclude_columns` will be included. Future columns will be automatically included. When specified, all other future columns will be automatically excluded from ingestion. This field in mutually exclusive with `exclude_columns`. |
| `primary_keys` | Sequence | A list of column names to use as primary keys for the table. |
| `sequence_by` | Sequence | The column names specifying the logical order of events in the source data. Spark Declarative Pipelines uses this sequencing to handle change events that arrive out of order. |
