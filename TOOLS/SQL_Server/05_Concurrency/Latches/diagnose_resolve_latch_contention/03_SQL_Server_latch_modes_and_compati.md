---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/03_SQL_Server_latch_modes_and_compati"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - SQL Server latch modes and compatibility

[← How does SQL Server use latches?](<02_How_does_SQL_Server_use_latches.md>) · [SQL Server Superlatches and sublatches →](<04_SQL_Server_Superlatches_and_sublat.md>) · section 3/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some latch contention is to be expected as a normal part of the operation of the SQL Server engine. It's inevitable that multiple concurrent latch requests of varying compatibility occur on a high concurrency system. SQL Server enforces latch compatibility by requiring the incompatible latch requests to wait in a queue until outstanding latch requests are completed.

Latches are acquired in one of five different modes, which relate to level of access. SQL Server latch modes can be summarized as follows:

- `KP`: Keep latch. Ensures that the referenced structure can't be destroyed. Used when a thread wants to look at a buffer structure. Because the KP latch is compatible with all latches except for the destroy (DT) latch, the KP latch is considered to be *lightweight*, meaning that the effect on performance when using it is minimal. Since the KP latch is incompatible with the DT latch, it prevents any other thread from destroying the referenced structure. For example, a KP latch prevents the structure it references from being destroyed by the lazy writer process. For more information about how the lazy writer process is used with SQL Server buffer page management, see [Write pages in the Database Engine](<../../../01_Architecture_and_Storage/Pages_and_Extents/writing_pages.md>).

- `SH`: Shared latch. Required to read the referenced structure (for example, read a data page). Multiple threads can simultaneously access a resource for reading under a shared latch.

- `UP`: Update latch. Compatible with `SH` (Shared latch) and KP, but no others and therefore doesn't allow an `EX` latch to write to the referenced structure.

- `EX`: Exclusive latch. Blocks other threads from writing to or reading from the referenced structure. One example of use would be to modify contents of a page for torn page protection.

- `DT`: Destroy latch. Must be acquired before destroying contents of referenced structure. For example, a DT latch must be acquired by the lazy writer process to free up a clean page before adding it to the list of free buffers available for use by other threads.

Latch modes have different levels of compatibility, for example, a shared latch (`SH`) is compatible with an update (UP) or keep (KP) latch but incompatible with a destroy latch (DT). Multiple latches can be concurrently acquired on the same structure as long as the latches are compatible. When a thread attempts to acquire a latch held in a mode that isn't compatible, it's placed into a queue to wait for a signal indicating the resource is available. A spinlock of type SOS_Task is used to protect the wait queue by enforcing serialized access to the queue. This spinlock must be acquired to add items to the queue. The SOS_Task spinlock also signals threads in the queue when incompatible latches are released, allowing the waiting threads to acquire a compatible latch and continue working. The wait queue is processed on a first in, first out (FIFO) basis as latch requests are released. Latches follow this FIFO system to ensure fairness and to prevent thread starvation.

Latch mode compatibility is listed in the following table (**Yes** indicates compatibility and **No** indicates incompatibility):

| Latch mode | KP | SH | UP | EX | DT |
| --- | --- | --- | --- | --- | --- |
| `KP` | Yes | Yes | Yes | Yes | No |
| `SH` | Yes | Yes | Yes | No | No |
| `UP` | Yes | Yes | No | No | No |
| `EX` | Yes | No | No | No | No |
| `DT` | No | No | No | No | No |
