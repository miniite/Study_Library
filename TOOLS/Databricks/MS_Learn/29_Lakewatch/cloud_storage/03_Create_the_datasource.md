---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/cloud_storage/03_Create_the_datasource"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cloud storage - Create the datasource

[← Prepare your data for ingestion](<02_Prepare_your_data_for_ingestion.md>) · [Attach parsers and create the datasource →](<04_Attach_parsers_and_create_the_data.md>) · section 3/4 of [Cloud storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Ingest files from Amazon S3, Azure Data Lake Storage, or Google Cloud Storage into a Lakewatch datasource using Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

From **Datasources**, click **Add datasource** and select **Custom datasource**. On the creation page, set the **Source type** to your storage location, then fill out the following fields:

- **Datasource name:** Enter a unique name for the datasource (for example, `Cloudflare_WAF`).
- **Data location:** Enter the path to the **directory** containing your data (for example, `s3://my-bucket/cloudtrail/`, `dbfs:/mnt/logs/`, or `/Volumes/catalog/schema/volume/`). The path must point to a directory, not an individual file. To ingest only files matching a pattern, you can include a glob pattern in the path. For example, `s3://my-bucket/logs/{2025,2026}/*.json.gz`. Supported characters are `*`, `?`, `{`, `}`, `[`, and `]`. For full syntax details, see the [Databricks autoloader path filtering documentation](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/patterns).
- **File format:** The format Lakewatch uses to parse the source data: JSON, JSONL, Parquet, CSV, XML, or text. Click **Infer with Genie** to have Genie suggest the format from a sample of your data.
- **Data ingestion:** Choose how much of the source to ingest. This choice takes effect only at first start.
  - **New data** (default): ingest only files that arrive after the datasource first starts. Files already present at the location are skipped.
  - **All data**: ingest the files already present at the location, then continue with files that arrive later.
- **Advanced settings:** Expand this optional section to configure:
  - **Raw output table name:** The name of the raw table that Lakewatch writes source events to before parsers run. Lakewatch creates it in your environment; the name is required.
  - **Performance optimized:** Use performance-optimized compute for faster ingestion (on) or standard compute (off). Defaults to the [workspace ingestion-compute setting](<../workspace_config.md>).

### File discovery and credentials

Lakewatch detects new files automatically. If the source's Unity Catalog external location has [file events](<../../06_Data_guides/manage_external_locations/_index.md>) configured, Lakewatch uses them; otherwise it lists the directory. There's no file-notification setting to configure in Lakewatch.

When the source is a Unity Catalog volume or external location, Lakewatch authenticates through it. There's no separate credential or secret-scope entry. Make sure the [run-as identity](<../datasources/04_Edit_datasource_settings.md#set-the-run-as-identity>) can read the Unity Catalog object and its backing storage credential.

### Preview the data

Once you set the data location and file format, review the **Data preview** at the bottom of the page. It shows the raw data as Lakewatch writes it: a `data` column holding each record and a `_metadata` column. Lakewatch samples a file from the configured **Data location**.

The sample affects only the preview; when the datasource runs, it ingests from its configured source.

### Time column handling

The `time` column is critical for clustering, streaming watermarks, and query performance. Lakewatch auto-detects and extracts it during setup, including when the timestamp is nested inside a VARIANT structure. Before writing each row to the raw table, Lakewatch replaces null `time` values with the ingestion timestamp (`lw_meta.ingestion_time`), so the raw table's `time` column is never null; it sets `lw_meta.missing_timestamp` to `true` for those rows so you can tell original event times from ingestion-time fallbacks.
