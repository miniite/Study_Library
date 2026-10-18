---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/durability_for_memory_optimized_tables/05_Merge_data_and_delta_files"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Durability for memory-optimized tables - Merge data and delta files

[← Access data and delta files](<04_Access_data_and_delta_files.md>) · [overview ↑](<_index.md>) · section 5/5 of [Durability for memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how In-Memory OLTP provides full durability for memory-optimized tables, by using transaction logging and by saving data changes to on-disk storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/durability-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The data for memory optimized tables is stored in one or more data and delta file pairs (also called a checkpoint file pair, or CFP). Data files store inserted rows and delta files reference deleted rows. During the execution of an OLTP workload, as the DML operations update, insert, and delete rows, new CFPs are created to persist the new rows, and the reference to the deleted rows is appended to delta files.

Over time, with DML operations, the number of data and delta files grow causing, causing increased disk space usage and increased recovery time.

To help prevent these inefficiencies, the older closed data and delta files are merged, based on a merge policy described later in this article, so the storage array is compacted to represent the same set of data, with a reduced number of files.

The merge operation takes as input one or more adjacent closed checkpoint file pairs (CFPs), which are pairs of data and delta files (called merge source) based on an internally defined merge policy, and produces one resultant CFP, called the merge target. The entries in each delta file of the source CFPs are used to filter rows from the corresponding data file to remove the data rows that aren't needed. The remaining rows in the source CFPs are consolidated into one target CFP. After the merge completes, the resultant merge-target CFP replaces the source CFPs (merge sources). The merge-source CFPs go through a transition phase before they're removed from storage.

In the following example, the memory-optimized table file group has four data and delta file pairs at timestamp 500 containing data from previous transactions. For example, the rows in the first data file correspond to transactions with timestamp greater than 100 and less than or equal to 200; alternatively represented as (100, 200]. The second and third data files are shown to be less than 50 percent full after accounting for the rows marked as deleted. The merge operation combines these two CFPs and creates a new CFP containing transactions with timestamp greater than 200 and less than or equal to 400, which is the combined range of these two CFPs. You see another CFP with range (500, 600] and non-empty delta file for transaction range (200, 400] shows that merge operation can be done concurrently with transactional activity including deleting more rows from the source CFPs.

![Diagram shows memory optimized table file group.](<../../../_media/storage_file_group_06be15.png>)

A background thread evaluates all closed CFPs using a merge policy and then initiates one or more merge requests for the qualifying CFPs. These merge requests are processed by the offline checkpoint thread. The evaluation of merge policy is done periodically and also when a checkpoint is closed.

### SQL Server merge policy

SQL Server implements the following merge policy:

- A merge is scheduled if two or more consecutive CFPs can be consolidated, after accounting for deleted rows, such that the resultant rows can fit into one CFP of target size. The target size of data and delta files corresponds to the original sizing, as described previously.

- A single CFP can be self-merged if the data file exceeds double the target size and more than half of the rows are deleted. A data file can grow larger than the target size if, for example, a single transaction or multiple concurrent transactions inserts or updates a large amount of data, forcing the data file to grow beyond its target size, because a transaction can't span multiple CFPs.

Here are some examples that show the CFPs to be merged under the merge policy:

| Adjacent CFPs source files (% full) | Merge selection |
| --- | --- |
| CFP0 (30%), CFP1 (50%), CFP2 (50%), CFP3 (90%) | (CFP0, CFP1)<br /><br />CFP2 isn't chosen as it makes the resultant data file greater than 100% of the ideal size. |
| CFP0 (30%), CFP1 (20%), CFP2 (50%), CFP3 (10%) | (CFP0, CFP1, CFP2). Files are chosen starting from left.<br /><br />CFP3 isn't chosen as it makes the resultant data file greater than 100% of the ideal size. |
| CFP0 (80%), CFP1 (30%), CFP2 (10%), CFP3 (40%) | (CFP1, CFP2, CFP3). Files are chosen starting from left.<br /><br />CFP0 is skipped because if combined with CFP1, the resultant data file is greater than 100% of the ideal size. |

Not all CFPs with available space qualify for merge. For example, if two adjacent CFPs are 60% full, they don't qualify for merge and each of these CFPs have 40% storage unused. In the worst case, all CFPs are 50% full, a storage utilization of only 50%. While the deleted rows might exist in storage because the CFPs don't qualify for merge, the deleted rows might have already been removed from memory by in-memory garbage collection. The management of storage and the memory is independent from garbage collection. Storage taken by active CFPs (not all CFPs are being updated) can be up to two times larger than the size of durable tables in memory.

### Life cycle of a CFP

CFPs transition through several states before they can be deallocated. Database checkpoints and log backups need to happen to transition the files through the phases, and ultimately clean up files that are no longer needed. For a description of these phases, see [sys.dm_db_xtp_checkpoint_files](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-db-xtp-checkpoint-files-transact-sql).

You can manually force the checkpoint followed by log backup to expedite the garbage collection. In production scenarios, the automatic checkpoints and log backups taken as part of backup strategy seamlessly transition CFPs through these phases without requiring any manual intervention. The effect of the garbage collection process is that databases with memory-optimized tables might have a larger storage size compared to its size in memory. If checkpoint and log backups don't happen, the on-disk footprint of checkpoint files continues to grow.

## Related content

- [Create and manage storage for memory-optimized objects](<../creating_and_managing_storage_for_memory_opti.md>)
