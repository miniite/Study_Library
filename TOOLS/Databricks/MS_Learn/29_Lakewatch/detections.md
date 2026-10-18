---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/detections"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/detections/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detections

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/detections/)

<!-- explainer:start -->
> **From Microsoft Learn** - In Lakewatch, a detection rule defines how the system searches event data and generates a signal for investigation when the rule's conditions are met.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/detections/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/detections/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

A detection rule (or *detection*) defines how the system searches event data and generates a [**signal**](<signals.md>) (a record containing key details for investigation) when the rule's conditions are met. Every detection rule runs your detection SQL over a time window on a schedule and generates a signal for each match. A rule can join tables, scan a whole table, or compute aggregates, which suits point-in-time analysis, baselining, and handling late-arriving logs.

You create detection rules in the UI at **Detection rules** using SQL or [SQL pipe syntax](https://www.databricks.com/blog/sql-gets-easier-announcing-new-pipe-syntax), written inline. To get started, import prebuilt detection rules from the [Content library](<content_library.md>).

## In this section

| Topic | Description |
| --- | --- |
| [Write detection rules](<write_detection_rules.md>) | How detection rules run, how to choose an approach for common patterns, and how to scope a rule to its time range |
| [Create and manage detection rules](<manage_detection_rules.md>) | Create, view, update, and delete detection rules in the UI |
| [Signals](<signals.md>) | Event records produced when events match a detection rule, with deduplication and a system table |
