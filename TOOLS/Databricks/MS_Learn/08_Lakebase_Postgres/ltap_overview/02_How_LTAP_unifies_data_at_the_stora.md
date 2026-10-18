---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/ltap_overview/02_How_LTAP_unifies_data_at_the_stora"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# LTAP architecture - How LTAP unifies data at the storage layer

[← The cost of keeping two stacks in sync](<01_The_cost_of_keeping_two_stacks_in.md>) · [The three pillars of LTAP →](<03_The_three_pillars_of_LTAP.md>) · section 2/5 of [LTAP architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how the LTAP architecture serves OLTP and OLAP on one logical copy of Lakebase data, without ETL, replicas, or CDC pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Rather than build a better pipeline between two stacks, LTAP removes the need for a pipeline at all. It does this by rethinking the database from storage up.

Lakebase already separates stateless Postgres compute from a durable storage layer of safekeepers, pageservers, and cloud object storage. A transaction commits once a quorum of safekeepers durably records its write-ahead log, and pageservers then asynchronously materialize those changes to cloud object storage, so the data no longer lives locked inside a single database engine.

Note

For how Lakebase separates compute and storage, see [Lakebase architecture](<../architecture/_index.md>).

LTAP adds one step to that storage layer. As Lakebase storage materializes data into object storage, it transcodes the row-oriented Postgres data into Parquet's columnar layout as the data lands in the lake, where it is readable through open table formats such as Delta and Iceberg. This transcoding is what lets a single copy of data serve both OLTP and OLAP workloads. It's designed so the columnar copy stays a faithful, efficient representation of the Postgres original:

- **Semantics are preserved.** Lakebase storage transcodes every value into its columnar form while keeping the original Postgres representation, so any Postgres-compatible engine can reinterpret the data without losing information. Types that don't map cleanly to Parquet, such as `NaN`, `NUMERIC` overflow, or extension types like vector, array, geography, and JSON, are preserved in an overflow field that holds the canonical Postgres representation.
- **Row versions are preserved.** The transcoding retains intermediate row versions, so the columnar copy carries the same version information as the row data.
- **Columnar data compresses well.** The columnar layout is highly compressed, which reduces storage footprint and the amount of data moved to and from object storage.

Transcoding runs entirely in the storage layer, isolated from the primary Postgres instance, so it doesn't affect your transactional serving workload. It builds on something Lakebase already does: flushing committed data to cloud object storage. LTAP simply adds the columnar format to that same flush. There is no pipeline for you to build, and no external process polling your database.

![Lakebase compute streams the WAL to the storage layer, where safekeepers commit it and Lakebase storage transcodes row-format Postgres data into columnar Parquet, readable through open table formats such as Delta and Iceberg.](<../../_media/ltap_two_data_formats_8bd440_0cb8cf.png>)

Not everything is transcoded. Postgres indexes stay in their original representation in the durable storage layer, rather than being converted to columns, so transactional point reads and lookups stay fast while the columnar copy serves analytics.

Because the data lives in externalized, versioned storage, creating a branch or restoring to a point in time is a metadata operation rather than a physical copy. You can branch a large production database in seconds, run an experiment or a risky migration against the branch, and discard it, without duplicating the underlying data.

Note

A Lakebase branch is a copy-on-write clone of your database's storage: it shares the parent's existing data and stores only what changes, so it duplicates no data up front. Point-in-time restore uses the same versioned storage to return a database to an earlier moment within its restore window. To learn more, see [Database branches](<../branches/_index.md>) and [Point-in-time restore](<../point_in_time_restore.md>).

This storage-level approach is what sets LTAP apart from change data capture (CDC). CDC replicates data out of your OLTP storage into a separate analytics tier using an external process that continuously polls the primary database and a pipeline that transforms row changes into columnar data. That pipeline consumes resources on your primary transactional database, makes you handle schema changes and edge cases yourself, and trades data freshness against pipeline cost, all while adding points of failure. LTAP takes a storage-level approach instead: Lakebase storage transcodes data into the lake as part of normal storage operation, with no external process competing with your workload and no pipeline for you to build or maintain.
