---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/ltap_overview/03_The_three_pillars_of_LTAP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# LTAP architecture - The three pillars of LTAP

[← How LTAP unifies data at the storage layer](<02_How_LTAP_unifies_data_at_the_stora.md>) · [Capabilities that implement LTAP →](<04_Capabilities_that_implement_LTAP.md>) · section 3/5 of [LTAP architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how the LTAP architecture serves OLTP and OLAP on one logical copy of Lakebase data, without ETL, replicas, or CDC pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unifying data at the storage layer gives LTAP three defining properties.

- **Universal governance.** Unity Catalog governs analytical access to one logical copy of your data across both workloads.
- **Purpose-built engines.** Postgres serves transactions and the Lakehouse serves analytics, and neither compromises the other.
- **A single logical copy in open storage.** Both engines read one copy of your data in open formats, with no replicas or pipelines to keep in sync.

![Unity Catalog governs one logical copy of data as Lakebase serves OLTP from Postgres pages and the Lakehouse serves OLAP from columnar Parquet, over a single copy in open storage with no replication.](<../../_media/ltap_governance_81bcf9_7797f3.png>)

### Universal governance

Unity Catalog governs analytical access to your data across both workloads. After you register a Lakebase database, Unity Catalog applies permissions, lineage, and audit to the external compute that reads it.

Note

Unity Catalog governance applies today to *analytical* access: the external compute, such as Lakehouse//RT and Change Data Feed, that reads your registered Lakebase data. It does not yet govern individual Postgres tables directly. Access through the *transactional* path, meaning applications and clients connecting to Postgres, is still controlled by standard Postgres privileges (`GRANT` and `REVOKE`), not by Unity Catalog. In practice, Unity Catalog governs analytical and lakehouse access, while Postgres roles and privileges govern transactional access.

### Purpose-built engines

Postgres serves your transactional workload and the Lakehouse serves analytics, each with the strengths it was built for. A common misconception is that unifying the two means your operational data becomes cold data sitting in Iceberg. That is not the case. Lakebase remains standard Postgres. Indexing, branching, point-in-time recovery, extensions, and low-latency point reads and writes all continue to work exactly as they do today.

Analytical reads don't compete with your transactional workload because they are isolated from the primary Postgres instance. When an analytical engine such as Lakehouse//RT queries live Lakebase data, it returns a fresh, transactionally consistent result without copying data:

- The engine reads the bulk of the data from the columnar copy in object storage, not from Postgres.
- To get a transactionally consistent view, it asks Postgres only for the current log sequence number (LSN), a single value that marks a position in the write-ahead log. This is a cheap metadata lookup.
- For the small set of very recent changes that have not yet materialized to the lake, it reads them from the pageserver and merges them on top.

Postgres serves none of the analytical read traffic beyond returning that single LSN, and transcoding runs in the storage layer, not on the Postgres instance that serves your application. Your operational workload keeps running as expected.

### A single logical copy in open storage

Because the data lives in the lake as columnar Parquet, readable through open table formats such as Delta and Iceberg, Lakebase (OLTP) and the Lakehouse (OLAP) share the same storage foundation. You maintain one logical copy of data across both workloads, instead of reconciling a transactional database against a separate analytical copy.

Each engine can cache or represent that data in a different *physical* format for performance. Lakebase uses Postgres pages for fast OLTP point reads, and analytical engines read columnar Parquet. You still work with a single *logical* dataset, rather than maintaining separate transactional and analytical copies and keeping them in sync.

Each table has a single writer, either Lakebase or the lakehouse. Both engines read that one logical copy, so the same data is available to your applications and to analytics without a second copy.

## Do you need to change how you use Lakebase

No. Adopting LTAP capabilities doesn't require a data migration or a change to how your applications connect to Lakebase. Lakebase remains standard Postgres: your existing extensions, indexes, queries, and application code continue to work unchanged. Each of the [LTAP capabilities](#ltap-capabilities) is independent, so you can adopt any of them whenever a workload needs it.
