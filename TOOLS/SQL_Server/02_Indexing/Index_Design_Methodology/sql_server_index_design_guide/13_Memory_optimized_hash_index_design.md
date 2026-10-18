---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/13_Memory_optimized_hash_index_design"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - Memory-optimized hash index design guidelines

[← Columnstore index architecture](<12_Columnstore_index_architecture.md>) · [Memory-optimized nonclustered index design guidelines →](<14_Memory_optimized_nonclustered_inde.md>) · section 13/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When using [In-Memory OLTP](<../../../01_Architecture_and_Storage/In-Memory_OLTP/overview_and_usage_scenarios/_index.md>), all memory-optimized tables must have at least one index. For a memory-optimized table, every index is also memory-optimized. Hash indexes are one of the possible index types in a memory-optimized table. For more information, see [Indexes on Memory-Optimized Tables](<../../Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/_index.md>).

### Memory-optimized hash index architecture

A hash index consists of an array of pointers, and each element of the array is called a hash bucket.

- Each bucket is 8 bytes, which are used to store the memory address of a link list of key entries.
- Each entry is a value for an index key, plus the address of its corresponding row in the underlying memory-optimized table.
- Each entry points to the next entry in a link list of entries, all chained to the current bucket.

The number of buckets must be specified at index creation time:

- The lower the ratio of buckets to table rows or to distinct values, the longer the average bucket link list is.
- Short link lists perform faster than long link lists.
- The maximum number of buckets in hash indexes is 1,073,741,824.

> **Tip**
> To determine the right `BUCKET_COUNT` for your data, see [Configure the hash index bucket count](#configure-the-hash-index-bucket-count).

The hash function is applied to the index key columns and the result of the function determines what bucket that key falls into. Each bucket has a pointer to rows whose hashed key values are mapped to that bucket.

The hashing function used for hash indexes has the following characteristics:

- The Database Engine has one hash function that is used for all hash indexes.
- The hash function is deterministic. The same input key value is always mapped to the same bucket in the hash index.
- Multiple index keys might be mapped to the same hash bucket.
- The hash function is balanced, meaning that the distribution of index key values over hash buckets typically follows a Poisson or bell curve distribution, not a flat linear distribution.
- Poisson distribution isn't an even distribution. Index key values aren't evenly distributed in the hash buckets.
- If two index keys are mapped to the same hash bucket, there's a *hash collision*. A large number of hash collisions can have a performance effect on read operations. A realistic goal is for 30 percent of the buckets to contain two different key values.

The interplay of the hash index and the buckets is summarized in the following image.

![Diagram showing interaction between hash index and buckets.](<../../../_media/hash_index_buckets_c1d772.png>)

### Configure the hash index bucket count

The hash index bucket count is specified at index create time, and can be changed using the `ALTER TABLE...ALTER INDEX REBUILD` syntax.

In most cases, the bucket count should be between 1 and 2 times the number of distinct values in the index key.
You might not always be able to predict how many values a particular index key has. Performance is usually still good if the `BUCKET_COUNT` value is within 10 times of the actual number of key values, and overestimating is generally better than underestimating.

Too *few* buckets can have the following drawbacks:

- More hash collisions of distinct key values.
- Each distinct value is forced to share the same bucket with a different distinct value.
- The average chain length per bucket grows.
- The longer the bucket chain, the slower the speed of equality lookups in the index.

Too *many* buckets can have the following drawbacks:

- Too high a bucket count can result in more empty buckets.
- Empty buckets affect the performance of full index scans. If scans are performed regularly, consider picking a bucket count close to the number of distinct index key values.
- Empty buckets use memory, though each bucket uses only 8 bytes.

> **Note**
> Adding more buckets does nothing to reduce the chaining together of entries that share a duplicate value. The rate of value duplication is used to decide whether a hash index or a nonclustered index is the appropriate index type, not to calculate the bucket count.

### Performance considerations for hash indexes

The performance of a hash index is:

- Excellent when the predicate in the `WHERE` clause specifies an *exact* value for each column in the hash index key. A hash index reverts to a scan given an inequality predicate.
- Poor when the predicate in the `WHERE` clause looks for a *range* of values in the index key.
- Poor when the predicate in the `WHERE` clause stipulates one specific value for the *first* column of a two column hash index key, but doesn't specify a value for *other* columns of the key.

> **Tip**
> The predicate must include *all* columns in the hash index key. The hash index requires the entire key to seek into the index.

If a hash index is used, and the number of unique index keys is more than 100 times smaller than the row count, consider either increasing to a larger bucket count to avoid large row chains, or use a [nonclustered index](#memory-optimized-nonclustered-index-architecture) instead.

### Create a hash index

When creating a hash index, consider:

- A hash index can exist only on a memory-optimized table. It can't exist on a disk-based table.
- A hash index is nonunique by default, but can be declared as unique.

The following example creates a unique hash index:

```sql
ALTER TABLE MyTable_memop ADD INDEX ix_hash_Column2
    UNIQUE HASH (Column2) WITH (BUCKET_COUNT = 64);
```

### Row versions and garbage collection in memory-optimized tables

In a memory-optimized table, when a row is affected by an `UPDATE` statement, the table creates an updated version of the row. During the update transaction, other sessions might be able to read the older version of the row, and so avoid the performance slowdown associated with a row lock.

The hash index could also have different versions of its entries to accommodate the update.

Later when the older versions are no longer needed, a garbage collection (GC) thread traverses the buckets and their link lists to clean away old entries. The GC thread performs better if the link list chain lengths are short. For more information, see [In-Memory OLTP Garbage Collection](<../../../01_Architecture_and_Storage/In-Memory_OLTP/in_memory_oltp_garbage_collection.md>).

<a id="inmem_nonclustered_index"></a>
