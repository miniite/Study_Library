---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/what_is_cdc/02_What_is_a_CDC_feed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture and snapshots - What is a CDC feed?

[← Benefits of CDC + How changes are applied: Current state or full history of changes](<01_Benefits_of_CDC_How_changes_are_ap.md>) · [What is a snapshot? →](<03_What_is_a_snapshot.md>) · section 2/7 of [Change data capture and snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Understand change data capture (CDC), snapshots, and slowly changing dimensions (SCD Type 1 and Type 2), and how to process each in Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/what-is-cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Change Data Capture (CDC) is a data integration pattern that captures changes made to data in a source system: inserts, updates, and deletes. Rather than processing entire datasets, CDC generates feeds containing only the modified records.

For example, if you have an employee table in Oracle with 50 rows, and one employee's job title changes, the CDC feed contains a single `UPDATE` record for that employee. This allows Azure Databricks to process only the changed records rather than reading the entire source table on every run.

Each CDC record from the source database includes:

- The operation type (`INSERT`, `UPDATE`, `DELETE`)
- The data values for the record
- A sequence number or timestamp for deterministic ordering

The sequence number ensures that late or out-of-order arrivals are applied correctly. Transactional databases such as SQL Server, MySQL, and Oracle generate CDC feeds natively. Delta tables also generate their own CDC feed, known as a Change Data Feed (CDF), making it straightforward to process changes from Delta sources as well.
