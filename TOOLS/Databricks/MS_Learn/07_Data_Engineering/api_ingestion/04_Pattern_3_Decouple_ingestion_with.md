---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/api_ingestion/04_Pattern_3_Decouple_ingestion_with"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest data from an API in pipelines - Pattern 3: Decouple ingestion with a scheduled job and Auto Loader

[← Pattern 2: High-volume or streaming APIs with the Python Data Source API](<03_Pattern_2_High_volume_or_streaming.md>) · [overview ↑](<_index.md>) · section 4/4 of [Ingest data from an API in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Ingest data from an HTTP or REST API into Lakeflow pipelines using a materialized view, the Python Data Source API, or a scheduled job with Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion](https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A common production pattern is to separate the API call from the pipeline. A scheduled job lands the raw API responses as files in a Unity Catalog volume, and the pipeline picks them up with Auto Loader. This isolates API-specific quirks like pagination and rate limits from your declarative transformation logic, and it gives you Auto Loader's exactly-once file tracking for free.

The following steps show you how to decouple ingestion with a scheduled job:

1. Write a notebook or script that calls the API and writes the raw JSON responses to a Unity Catalog volume. Read the API credentials from a secret. See [Secret management](<../../26_Security_compliance/secrets/_index.md>).

   ```python
   import requests, json, time

   token = dbutils.secrets.get(scope="<scope-name>", key="<secret-name>")
   volume_path = "/Volumes/main/raw/landing/api_events"

   resp = requests.get(
       "https://api.example.com/v1/events",
       headers={"Authorization": f"Bearer {token}"},
       timeout=30,
   )
   resp.raise_for_status()
   # One file per run; the pipeline's Auto Loader tracks which files it has ingested.
   with open(f"{volume_path}/events_{int(time.time())}.json", "w") as f:
       json.dump(resp.json()["data"], f)
   ```
2. Schedule the notebook or script to run on its own with Lakeflow Jobs. See [Lakeflow Jobs](<../jobs.md>).
3. In your pipeline, define a streaming table that reads the landed files with Auto Loader:

   ```python
   from pyspark import pipelines as dp

   @dp.table(name="api_events_bronze")
   def api_events_bronze():
       return (
           spark.readStream.format("cloudFiles")
               .option("cloudFiles.format", "json")
               .load("/Volumes/main/raw/landing/api_events")
       )
   ```

For more about reliable file ingestion with Auto Loader, see [Load files from cloud object storage](<../load/_index.md>) and [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).

## Best practices for API ingestion

- **Keep secrets out of source code.** Store API tokens and keys in Azure Databricks secret scopes and read them at runtime. See [Secret management](<../../26_Security_compliance/secrets/_index.md>).
- **Validate responses early.** Add [expectations](<../expectations/_index.md>) on the ingested rows to catch malformed API responses before they flow downstream.
- **Handle pagination and rate limits.** Loop over pages and add retry with backoff so a transient failure doesn't fail the whole update.

## Additional resources

- [Load data in pipelines](<../load/_index.md>)
- [Lakeflow Connect connector concepts](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/)
- [PySpark custom data sources](<../../22_Apache_Spark/datasources/_index.md>)
- [Manage data quality with pipeline expectations](<../expectations/_index.md>)
