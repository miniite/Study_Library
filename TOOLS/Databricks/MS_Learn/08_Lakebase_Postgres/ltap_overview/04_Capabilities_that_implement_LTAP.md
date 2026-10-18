---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/ltap_overview/04_Capabilities_that_implement_LTAP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# LTAP architecture - Capabilities that implement LTAP

[← The three pillars of LTAP](<03_The_three_pillars_of_LTAP.md>) · [How to approach implementation →](<05_How_to_approach_implementation.md>) · section 4/5 of [LTAP architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how the LTAP architecture serves OLTP and OLAP on one logical copy of Lakebase data, without ETL, replicas, or CDC pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You put the LTAP architecture into practice through a set of Lakebase capabilities. Each one builds on the shared storage foundation described above, and together they cover the paths data takes through LTAP:

- **Govern and register**: bring Lakebase data under Unity Catalog.
- **Serve lakehouse data in Lakebase**: synced tables.
- **Query live Lakebase data**: Lakehouse//RT for analytics, Lakebase Change Data Feed for change streams.

The following diagram shows how these capabilities write to and read from one copy of your data, governed by Unity Catalog.

![How data moves through LTAP: synced tables and LTAP Direct Writes load lakehouse data into Lakebase, the application writes and reads Lakebase transactionally, Lakebase materializes to one copy of data in open storage governed by Unity Catalog, and Lakehouse//RT reads that copy live while Change Data Feed streams row-level changes to Delta tables and pipelines.](<../../_media/ltap_how_data_moves_69bfbd_c36a49.png>)

Lakehouse//RT and Lakebase Change Data Feed both read the same underlying data but represent it differently. Lakehouse//RT reads the current state of live Postgres data for analytics. Change Data Feed delivers a stream of row-level changes for downstream pipelines and audit. Neither is the external CDC that LTAP removes: both operate on the single copy of data.

The following table lists every LTAP capability and what it does, along with its release status on your cloud. Availability varies by cloud, so a capability that isn't offered on your cloud is marked as not available.

| Capability | Status | Description |
| --- | --- | --- |
| [Register Lakebase in Unity Catalog](<../register_uc/_index.md>) | GA | Govern analytical access to Lakebase data and run cross-source queries from the lakehouse. |
| [Serve data with synced tables](<../sync_tables/_index.md>) | GA | Serve Unity Catalog table data in Lakebase for low-latency OLTP reads. LTAP Direct Writes (Beta) accelerates the initial load in every sync mode, plus full refreshes. |
| [Lakehouse//RT](<../../18_Compute/real_time/_index.md>) querying Lakebase | Beta | Run transactionally consistent OLAP queries on live Postgres data, without impacting Lakebase OLTP performance. |
| [Lakebase Change Data Feed](<../lakebase_cdf/_index.md>) | Public Preview | Store row-level changes from Lakebase Postgres tables as Unity Catalog Delta tables for downstream pipelines and audit. |
