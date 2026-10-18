---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/how_online_index_operations_work/02_Online_index_activities"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/how-online-index-operations-work"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How online index operations work - Online index activities

[← Online index structures](<01_Online_index_structures.md>) · [Source structure activities →](<03_Source_structure_activities.md>) · section 2/3 of [How online index operations work](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - How Online Index Operations Work
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/how-online-index-operations-work](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/how-online-index-operations-work); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

During an online index operation, such as creating a clustered index on a nonindexed table (heap), the source and target go through three phases: preparation, build, and final. 

You can use the `progress_report_online_index_operation` extended event to monitor the progress of an online index operation.

The following illustration shows the process for creating an initial clustered index online. The source object (the heap) has no other indexes. The source and target structure activities are shown for each phase; concurrent user `SELECT`, `INSERT`, `UPDATE`, and `DELETE` operations are also shown. The preparation, build, and final phases are indicated together with the lock modes used in each phase.

![Diagram showing the activities performed during online index operation.](<../../../_media/online_index_7b2edc.gif>)
