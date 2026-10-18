---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/api_ingestion/02_Pattern_1_Periodic_pulls_as_a_mate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest data from an API in pipelines - Pattern 1: Periodic pulls as a materialized view

[← Prerequisites](<01_Prerequisites.md>) · [Pattern 2: High-volume or streaming APIs with the Python Data Source API →](<03_Pattern_2_High_volume_or_streaming.md>) · section 2/4 of [Ingest data from an API in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Ingest data from an HTTP or REST API into Lakeflow pipelines using a materialized view, the Python Data Source API, or a scheduled job with Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion](https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For small-to-medium payloads pulled once per pipeline run, write a Python function that calls the API and returns a Spark DataFrame. Because the dataset is a materialized view, the pipeline re-runs the function fully and idempotently every time the pipeline updates.

The following steps show you how to build a materialized view with periodic pulls:

1. Store the API token in a secret, then map it to a Spark configuration property in your pipeline settings so the pipeline code can read it. Add the property to the `spark_conf` block of the pipeline's cluster configuration:

   ```json
   {
     "clusters": [
       {
         "spark_conf": {
           "api.token": "{{secrets/<scope-name>/<secret-name>}}"
         }
       }
     ]
   }
   ```

   The code in the next step reads this value with `spark.conf.get("api.token")`. For more about configuring secrets in pipeline settings, see [Securely access storage credentials with secrets in a pipeline](<../load/_index.md>).
2. Define a materialized view that calls the API and returns the response as a DataFrame:

   ```python
   import requests
   from pyspark import pipelines as dp
   from pyspark.sql import Row

   @dp.materialized_view(
       name="exchange_rates_bronze",
       comment="Daily FX rates pulled from a public REST API",
   )
   def exchange_rates_bronze():
       resp = requests.get(
           "https://api.example.com/v1/rates",
           params={"base": "USD"},
           headers={"Authorization": f"Bearer {spark.conf.get('api.token')}"},
           timeout=30,
       )
       resp.raise_for_status()
       rates = resp.json()["rates"]
       rows = [Row(currency=k, rate=float(v), as_of_date=resp.json()["date"]) for k, v in rates.items()]
       return spark.createDataFrame(rows)
   ```
3. Handle pagination inside the function by looping over pages and concatenating the results before you return the DataFrame:

   ```python
   import requests
   from pyspark import pipelines as dp
   from pyspark.sql import Row

   @dp.materialized_view(
       name="customers_bronze",
       comment="Customers pulled from a paginated REST API",
   )
   def customers_bronze():
       token = spark.conf.get("api.token")
       rows = []
       url = "https://api.example.com/v1/customers"
       while url:  # follow the API's next-page cursor until exhausted
           resp = requests.get(
               url,
               headers={"Authorization": f"Bearer {token}"},
               timeout=30,
           )
           resp.raise_for_status()
           payload = resp.json()
           rows.extend(Row(**record) for record in payload["data"])
           url = payload.get("next")  # None on the last page
       return spark.createDataFrame(rows)
   ```

   Add retry and backoff logic around the request for resilience.

This pattern re-reads the full API response on every pipeline update, so use it only when the payload is bounded. For incremental reads, use pattern 2.
