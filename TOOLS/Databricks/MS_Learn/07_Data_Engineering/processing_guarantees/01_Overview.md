---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/processing_guarantees/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Processing guarantees in Lakeflow pipelines - Overview

[← overview](<_index.md>) · [How it works →](<02_How_it_works.md>) · section 1/3 of [Processing guarantees in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Understand idempotency and where Lakeflow pipelines give you exactly-once processing by default, versus the edges where you must add idempotent writes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Two related properties determine whether re-running a pipeline is safe:

- **Idempotency** means a pipeline produces the same result no matter how many times you run it over the same input. Re-running after a failure, backfilling a date range twice, or manually retriggering a job never creates duplicate rows or corrupts state.
- **Processing guarantee** describes how many times each record affects the result. *At-least-once* processing guarantees every record is processed, but a failure and retry might process some records more than once, which risks duplicates. *Exactly-once* processing guarantees every record affects the result as if it were processed precisely one time, even across retries, with no duplicates and no gaps.

Lakeflow pipelines are idempotent by default for the pieces they manage, and give you exactly-once processing within their own managed tables. The important thing to understand is where those guarantees stop being automatic, so you can add the right safeguards at the edges of your pipeline.
