---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/ltap_overview/05_How_to_approach_implementation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# LTAP architecture - How to approach implementation

[← Capabilities that implement LTAP](<04_Capabilities_that_implement_LTAP.md>) · [overview ↑](<_index.md>) · section 5/5 of [LTAP architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how the LTAP architecture serves OLTP and OLAP on one logical copy of Lakebase data, without ETL, replicas, or CDC pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now that you know the capabilities, the question is which ones your workload needs. You implement LTAP by combining the capabilities that match how data flows through your architecture.

The key decision is direction: for each dataset, which system owns the write? Each table has a single writer, and that determines which capabilities you use.

- **Lakebase owns the write.** Your application writes to Postgres, and you want that operational data available for analytics without copying it out. For instance, a sales application writes orders and payments to Lakebase as they happen. Use Lakehouse//RT to run a live revenue dashboard on those orders, or Lakebase Change Data Feed to stream each order change into a downstream pipeline or audit log.
- **The lakehouse owns the write.** Your data is produced or maintained in the lakehouse, and you want low-latency OLTP reads on it from your application. For instance, a nightly lakehouse job computes product recommendations or a pricing table. Use [synced tables](<../sync_tables/_index.md>) to serve that data into Lakebase so your application can read it with low latency.

Map each dataset to one of these directions, [register the database in Unity Catalog](<../register_uc/_index.md>) for governance, then follow the capability docs to implement each path. A single application often uses both directions: serving reference data from the lakehouse into Postgres, while exposing its own transactional writes back to analytics. Availability varies by cloud, so check the capability table above to confirm what's offered on your cloud.

## Next steps

- **Lakebase architecture**: Understand how Lakebase separates stateless compute from durable storage. See [Lakebase architecture](<../architecture/_index.md>).
- **Register a database in Unity Catalog**: Govern Lakebase data and query it from the lakehouse. See [Register a Lakebase database in Unity Catalog](<../register_uc/_index.md>).
- **Serve data with synced tables**: Sync Unity Catalog table data into Lakebase for low-latency reads. See [Serve lakehouse data with synced tables](<../sync_tables/_index.md>).

- **Lakebase Change Data Feed**: Stream row-level changes to the lakehouse for pipelines and audit. See [Lakebase Change Data Feed](<../lakebase_cdf/_index.md>).

## Additional resources

- **Announcement**: [Databricks launches LTAP: the first Lake Transactional/Analytical Processing architecture](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-ltap-first-lake-transactionalanalytical)
- **Engineering blog**: [From monolith to Lakebase to LTAP: rethinking the database from storage up](https://www.databricks.com/blog/lakebase-ltap-rethinking-database-storage)
- **Demo**: [LTAP: The first Lake Transactional/Analytical Processing architecture](https://www.youtube.com/watch?v=19nQxHcWDg0)
