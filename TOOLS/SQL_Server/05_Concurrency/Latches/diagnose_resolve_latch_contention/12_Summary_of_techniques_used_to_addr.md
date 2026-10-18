---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/12_Summary_of_techniques_used_to_addr"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - Summary of techniques used to address latch contention

[← Handle latch contention for different table patterns](<11_Handle_latch_contention_for_differ.md>) · [Walkthrough: Diagnose a latch contention →](<13_Walkthrough_Diagnose_a_latch_conte.md>) · section 12/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following two sections provide a summary of the techniques that can be used to address excessive latch contention:

### Non-sequential key/index

**Advantages:**

- Allows the use of other partitioning features, such as archiving data using a sliding window scheme and partition switch functionality.

**Disadvantages:**

- Possible challenges when choosing a key/index to ensure 'close enough to' uniform distribution of inserts all of the time.
- GUID as a leading column can be used to guarantee uniform distribution with the caveat that it can result in excessive page-split operations.
- Random inserts across B-Tree can result in too many page-split operations and lead to latch contention on non-leaf pages.

### Hash partitioning with computed column

**Advantages:**

- Transparent for inserts.

**Disadvantages:**

- Partitioning can't be used for intended management features such as archiving data using partition switch options.
- Can cause partition elimination issues for queries including individual and range-based select/update, and queries that perform a join.
- Adding a persisted computed column is an offline operation.

> **Tip**
> For more techniques, see the blog post [PAGELATCH_EX waits and heavy inserts](https://techcommunity.microsoft.com/blog/sqlserver/pagelatch-ex-waits-and-heavy-inserts/384289).
