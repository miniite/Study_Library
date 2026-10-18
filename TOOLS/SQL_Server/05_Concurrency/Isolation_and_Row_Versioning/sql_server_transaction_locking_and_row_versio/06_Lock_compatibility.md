---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/06_Lock_compatibility"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Lock compatibility

[← Lock modes](<05_Lock_modes.md>) · [Key-range locking →](<07_Key_range_locking.md>) · section 6/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lock compatibility controls whether multiple transactions can acquire locks on the same resource at the same time. If a resource is already locked by another transaction, a new lock request can be granted only if the mode of the requested lock is compatible with the mode of the existing lock. If the mode of the requested lock isn't compatible with the existing lock, the transaction requesting the new lock waits for the existing lock to be released or for the lock timeout interval to expire. For example, no lock modes are compatible with exclusive locks. While an exclusive (`X`) lock is held, no other transaction can acquire a lock of any kind (shared, update, or exclusive) on that resource until the exclusive (`X`) lock is released. Conversely, if a shared (`S`) lock has been applied to a resource, other transactions can also acquire a shared lock or an update (`U`) lock on that resource even if the first transaction hasn't completed. However, other transactions can't acquire an exclusive lock until the shared lock has been released.

<a id="lock_compat_table"></a>

 The following table shows the compatibility of the most commonly encountered lock modes.

| Existing granted mode | `IS` | `S` | `U` | `IX` | `SIX` | `X` |
| --- | --- | --- | --- | --- | --- | --- |
| **Requested mode** |
| **Intent shared (`IS`)** | Yes | Yes | Yes | Yes | Yes | No |
| **Shared (`S`)** | Yes | Yes | Yes | No | No | No |
| **Update (`U`)** | Yes | Yes | No | No | No | No |
| **Intent exclusive (`IX`)** | Yes | No | No | Yes | No | No |
| **Shared with intent exclusive (`SIX`)** | Yes | No | No | No | No | No |
| **Exclusive (`X`)** | No | No | No | No | No | No |

> **Note**
> An intent exclusive (`IX`) lock is compatible with an `IX` lock mode because `IX` means the intention is to update only some of the rows rather than all of them. Other transactions that attempt to read or update some of the rows are also permitted as long as they aren't the same rows being updated by other transactions. Further, if two transactions attempt to update the same row, both transactions are granted an `IX` lock at table and page level. However, one transaction is granted an `X` lock at row level. The other transaction must wait until the row-level lock is removed.

<a id="lock_matrix"></a>

 Use the following table to determine the compatibility of all the lock modes available in the Database Engine.

![Diagram showing a matrix of lock conflicts and compatibility.](<../../../_media/sql_server_lock_conflict_compatibility_b142de.png>)

| Key | Description |
| --- | --- |
| `N` | No conflict |
| `I` | Illegal |
| `C` | Conflict |
| `NL` | No lock |
| `SCH-S` | Schema stability lock |
| `SCH-M` | Schema modification lock |
| `S` | Shared |
| `U` | Update |
| `X` | Exclusive |
| `IS` | Intent shared |
| `IU` | Intent update |
| `IX` | Intent exclusive |
| `SIU` | Share with intent update |
| `SIX` | Share with intent exclusive |
| `UIX` | Update with intent exclusive |
| `BU` | Bulk update |
| `RS-S` | Shared range-shared |
| `RS-U` | Shared range-update |
| `RI-N` | Insert range-null |
| `RI-S` | Insert range-shared |
| `RI-U` | Insert range-update |
| `RI-X` | Insert range-exclusive |
| `RX-S` | Exclusive range-shared |
| `RX-U` | Exclusive range-update |
| `RX-X` | Exclusive range-exclusive |
