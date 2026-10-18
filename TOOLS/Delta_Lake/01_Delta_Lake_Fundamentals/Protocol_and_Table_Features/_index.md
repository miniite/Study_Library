---
id: "TOOLS/Delta_Lake/01_Delta_Lake_Fundamentals/Protocol_and_Table_Features"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Protocol Versions and Table Features

**L4 Advanced** · [↑ Delta Lake Fundamentals](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** The Delta protocol version and table features declare which capabilities a client must understand to read or write a table safely; upgrading a table can lock out older clients.

### 1. The big picture
Delta is a living specification. New capabilities — column mapping, deletion vectors, generated columns, change data feed, liquid clustering — change how files and the log must be interpreted. A reader that does not understand a feature might return wrong data (for example, showing rows that a deletion vector marked deleted). To prevent that, every table records minimum **reader** and **writer** protocol versions in its `protocol` action, and clients refuse to operate on tables they cannot handle.

### 2. Core concepts and vocabulary
- **`minReaderVersion` / `minWriterVersion`** — lowest client versions allowed to read / write.
- **Table features** — from reader version 3 / writer version 7 onward, individual named features replace the monolithic version numbers (`readerFeatures`, `writerFeatures`).
- **Reader feature** — one that affects how data is read (deletion vectors, column mapping, type widening).
- **Writer-only feature** — one only writers must honour (e.g. CHECK constraints, generated columns, append-only).
- **Upgrade** — raising protocol, done explicitly or implicitly when enabling a feature.
- **Downgrade / drop feature** — `ALTER TABLE … DROP FEATURE` where supported, after rewriting data to not need it.

### 3. How it works, step by step
1. Table created with a default protocol appropriate to the runtime and requested properties.
2. You enable a feature, e.g. `ALTER TABLE t SET TBLPROPERTIES ('delta.enableDeletionVectors' = true)`.
3. Delta commits a new `protocol` action adding that feature to required lists.
4. Any client opening the table checks the protocol: if it lacks a required feature it fails fast with a clear error.
5. Protocol upgrades are one-way unless a feature is explicitly dropped.

### 4. Worked example
```sql
DESCRIBE DETAIL sales;
-- minReaderVersion | minWriterVersion | tableFeatures
--       1          |        2         | []

ALTER TABLE sales SET TBLPROPERTIES ('delta.columnMapping.mode' = 'name');
-- protocol becomes reader 2 / writer 5, or reader 3 / writer 7 with features

DESCRIBE DETAIL sales;   -- now shows columnMapping in tableFeatures
```
After this, an old Spark/Delta connector that predates column mapping cannot open `sales`. Check every consumer (BI connector, Trino, delta-rs version) before upgrading.

### 5. Under the hood
Protocol info lives in the log as `{"protocol":{"minReaderVersion":3,"minWriterVersion":7,"readerFeatures":["deletionVectors"],"writerFeatures":["deletionVectors"]}}`. Features can be implicitly *supported* by being listed, and *active* when the table actually uses them. Since the protocol is checked at table load, enforcement is automatic and independent of data files.

### 6. Performance and design implications
- Features such as deletion vectors speed up writes but add read-time work and compatibility constraints.
- Prefer enabling features deliberately and per table rather than via global session defaults.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `DESCRIBE DETAIL` | Shows protocol and features | Before sharing a table |
| `ALTER TABLE … SET TBLPROPERTIES` | Enable a feature | Opt in deliberately |
| `ALTER TABLE … DROP FEATURE` | Remove a feature | Restore client compatibility |
| `delta.minReaderVersion` / `delta.minWriterVersion` | Explicit protocol bump | Rarely; features are preferred |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| All consumers run recent Delta clients | Tables are read by unknown or pinned external engines |

### 9. Common mistakes
- Upgrading protocol in a notebook default → older jobs fail → test all readers first.
- Assuming protocol can always be rolled back → some features cannot be dropped easily → plan upgrades as one-way.

### 10. 🎯 Interview kit
**30-second answer:** The protocol action sets minimum reader/writer versions and required features; it protects readers from misinterpreting data, but raising it can exclude older clients.

**Structure a longer answer:** clarify → core mechanism → trade-offs → close with a real scenario.

**Likely follow-ups:**
- *What is a reader feature?* → One that changes how data must be read, e.g. deletion vectors.
- *How do you check compatibility?* → `DESCRIBE DETAIL`, compare with client capabilities.

**Signals interviewers look for:** awareness that enabling a feature is a compatibility decision.

### 11. Check yourself
- [ ] Explain why a client refuses to read a table with an unknown reader feature.
- [ ] Name one reader feature and one writer-only feature.
- [ ] Describe a safe rollout plan for enabling a new table feature.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Introduction to the Delta Lake Lakehouse Format › Table Features
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Compute Engines for Lakehouse Architectures › Supported Version and Features
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Storage The Heart of the Lakehouse › Supported Features
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Storage The Heart of the Lakehouse › Current and Future Versions
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Schema Handling › Rewrite the table with the overwriteSchema setting\
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Architecting Your Lakehouse › Serializable writes
- *Ultimate Data Engineering with Databricks* — Mayank Malhotra — Chapter 2: Mastering Delta Tables in Databricks › Data Versioning
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — D
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Interoperability and New Formats
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Storage The Heart of the Lakehouse › Key Design Considerations

