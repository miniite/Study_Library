---
id: "TOOLS/Databricks/MS_Learn/18_Compute/limitations/06_Caching_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless compute limitations - Caching limitations

[← Compute-specific limitations](<05_Compute_specific_limitations.md>) · [Hive limitations →](<07_Hive_limitations.md>) · section 6/7 of [Serverless compute limitations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn about the current limitations of serverless compute for notebooks and jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Metadata is cached in serverless compute sessions. Because of this, the session context might not fully reset when switching catalogs. To clear the session context, reset the serverless compute resource or start a new session.
- Dataframe and SQL cache APIs are not supported on serverless compute. Using any of these APIs or SQL commands results in an exception.
  - [df.cache(), df.persist()](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.cache.html)
  - [df.unpersist()](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.unpersist.html)
  - [df.checkpoint()](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.checkpoint.html)
  - [spark.catalog.cacheTable()](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.Catalog.cacheTable.html)
  - [spark.catalog.uncacheTable()](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.Catalog.uncacheTable.html)
  - [spark.catalog.clearCache()](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.Catalog.clearCache.html)
  - [CACHE TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-cache-cache-table)
  - [UNCACHE TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-cache-uncache-table)
  - [REFRESH TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-cache-refresh-table)
  - [CLEAR CACHE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-cache-clear-cache)
- The Spark ML model cache is limited to 1 GB (1073741824 bytes) per session, and a single model is limited to 100 MB. Both limits are lower on serverless compute than on classic compute, and neither can be changed. Exceeding the session limit raises [ML\_CACHE\_SIZE\_OVERFLOW\_EXCEPTION](https://learn.microsoft.com/en-us/azure/databricks/error-messages/connect-ml-error-class#ml_cache_size_overflow_exception). Exceeding the per-model limit raises [MODEL\_SIZE\_OVERFLOW\_EXCEPTION](https://learn.microsoft.com/en-us/azure/databricks/error-messages/connect-ml-error-class#model_size_overflow_exception). To free space in the cache, delete the Python references to models you no longer use. Models left unused for 15 minutes move to local disk and still count toward the session limit.
