---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/what_is_cdc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture and snapshots

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand change data capture (CDC), snapshots, and slowly changing dimensions (SCD Type 1 and Type 2), and how to process each in Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data engineers often need to replicate data from sources upstream of Azure Databricks, such as relational databases (Oracle, Postgres, SQL Server), into Azure Databricks for analytics, reporting, and machine learning. As operational systems change, analytical tables must stay synchronized with those changes.

Some teams need to reflect the current state of their operational databases for reporting and analytics. Others need to preserve a full history of changes for auditability, regulatory requirements, or customer analytics.

Change data capture (CDC) treats a database as a set of changes, rather than as a complete static database. The following diagram shows that when a row in a source table that contains employee data is updated, it generates a new set of rows in a CDC feed that contains *only* the changes. Each row of the CDC feed typically contains additional metadata, including the operation such as `UPDATE` and a column that can be used to deterministically order each row in the CDC feed so that you can handle out-of-order updates. For example, the `sequenceNum` column in the following diagram determines the row order in the CDC feed:

![Change data capture overview.](<../../_media/dlt_cdc_overview_2c1410_85669d.png>)

CDC allows you to just view the changes to the data for simpler transactions when updating the database in a downstream system. It can also allow you to see the history of the database, if that is a requirement.

The challenge is that source systems provide data in different formats. Some emit change feeds that capture individual changes (inserts, updates, deletes). Others only provide periodic snapshots of the entire table. Each format requires different processing approaches to keep downstream tables accurate and up to date.

Historically, teams have relied on custom `MERGE INTO` logic to apply these changes, whether from change feeds or by comparing snapshots. This approach is complex and error-prone, requiring staging tables, window functions, and sequencing assumptions that are difficult to reason about and maintain as pipelines evolve.

## Sections (read in order)

1. [Benefits of CDC + How changes are applied: Current state or full history of changes](<01_Benefits_of_CDC_How_changes_are_ap.md>)
2. [What is a CDC feed?](<02_What_is_a_CDC_feed.md>)
3. [What is a snapshot?](<03_What_is_a_snapshot.md>)
4. [Automatically process CDC feeds](<04_Automatically_process_CDC_feeds.md>)
5. [Automatically process snapshots](<05_Automatically_process_snapshots.md>)
6. [Additional CDC capabilities](<06_Additional_CDC_capabilities.md>)
7. [Recommendations](<07_Recommendations.md>)
