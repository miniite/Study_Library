---
id: "TOOLS/Databricks/MS_Learn/18_Compute/limitations/01_Language_and_API_support"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless compute limitations - Language and API support

[← overview](<_index.md>) · [Data access and storage →](<02_Data_access_and_storage.md>) · section 1/7 of [Serverless compute limitations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn about the current limitations of serverless compute for notebooks and jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- R is not supported.
- Only Spark Connect APIs are supported. Spark RDD APIs are not supported.
- Spark Connect, which is used by serverless compute, defers analysis and name resolution to execution time, which may change the behavior of your code. See [Compare Spark Connect to Spark Classic](<../../22_Apache_Spark/connect_vs_classic.md>).
- ANSI mode is enabled by default. Invalid casts, arithmetic overflow, and malformed input raise runtime errors instead of silently returning `NULL` or an incorrect result. For information on how to handle operations that change behavior and the limits on opting out, see the [SQL behavior differences section](<../migration/_index.md>) of the migration guide.
- The default session time zone is `Etc/UTC` (Coordinated Universal Time). To use a different time zone, set `spark.sql.session.timeZone`. See [Configure Spark properties for serverless notebooks and jobs](<../../22_Apache_Spark/conf.md#serverless>).
- When creating a DataFrame from local data using `spark.createDataFrame`, row sizes cannot exceed 128MB.
