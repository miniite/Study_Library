---
id: "TOOLS/Delta_Lake/01_Delta_Lake_Fundamentals/Ecosystem_and_Interoperability"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# The Delta Ecosystem: Connectors, Kernel and UniForm

**L4 Advanced** · [↑ Delta Lake Fundamentals](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Because Delta is an open protocol over Parquet plus a JSON log, any engine that implements (or links a library that implements) the protocol can read and write the same table — Spark, Flink, Trino, Rust, Kafka ingest and more.

### 1. The big picture
A Delta table is just files in object storage: Parquet data and a `_delta_log` directory. Nothing ties it to Spark. The ecosystem exists so the *same* table can be written by a streaming job, queried by a SQL engine and read from a notebook with no copies. The hard part is that every connector must understand the protocol (log replay, checkpoints, deletion vectors, table features). Delta Kernel and UniForm are the two answers to keeping that tractable.

### 2. Core concepts and vocabulary
- **Connector** — a library that lets an engine or framework read/write Delta tables natively.
- **Delta Standalone** — older JVM library for reading/writing without Spark (superseded by Kernel).
- **delta-rs / `deltalake`** — native Rust implementation with Python bindings; no JVM needed.
- **Delta Kernel** — library that implements the log protocol (replay, data skipping, DV filtering) behind a narrow, stable API; connectors only handle their own engine's I/O.
- **Kafka Delta Ingest** — Rust service that streams Kafka topics into Delta tables.
- **UniForm** — writes extra Iceberg (or Hudi) metadata alongside the Delta log so Iceberg readers can see the table.

### 3. How it works, step by step
1. A connector locates the table root and lists/reads `_delta_log` (last checkpoint + later JSON commits).
2. It replays `add`/`remove` actions to get the set of live Parquet files for a version.
3. It applies partition pruning and min/max statistics against the query filters (data skipping).
4. It reads the surviving files, applying deletion vectors/column mapping as required by the table's protocol.
5. Writers add files, then commit a new JSON entry atomically (optimistic concurrency).

With Kernel, steps 1–4 are inside the library: the connector asks "which files for this schema and filter?" and gets a scan plan back.

### 4. Worked example
```python
# No Spark: write and read a Delta table with delta-rs
import pandas as pd
from deltalake import DeltaTable, write_deltalake

write_deltalake("/data/events", pd.DataFrame({"id": [1, 2], "kind": ["a", "b"]}))
dt = DeltaTable("/data/events")
print(dt.version(), dt.files())
print(dt.to_pandas())
```
The same `/data/events` path can then be queried by Spark, Trino or Flink, because each reads the same log.

### 5. Under the hood
Before Kernel, each connector re-implemented log replay, so every new protocol feature (deletion vectors, column mapping) needed work in every connector and lagged. Kernel centralises protocol logic (JSON/Parquet log reading, replay, skipping, DV application) in Java and Rust, and exposes engine hooks so Spark, Trino etc. can plug in their own fast Parquet readers. New features then arrive by upgrading the Kernel dependency. UniForm takes the opposite approach: leave the Delta write path alone and asynchronously generate Iceberg metadata pointing at the *same* Parquet files, so no data is duplicated.

### 6. Performance and design implications
- Connectors that skip Spark have low startup cost — good for APIs and small jobs, poor for huge shuffles.
- Check feature support per engine: a table using deletion vectors or column mapping may not be readable by an older connector.
- Concurrent writers from different engines are safe only if the storage layer gives atomic put-if-absent (S3 needs a locking provider or the newer conditional-writes support).

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `write_deltalake`, `DeltaTable` (delta-rs) | Read/write without Spark | Python services, tests |
| `delta-flink` sink/source | Stream into/out of Delta from Flink | Flink pipelines |
| Kafka Delta Ingest | Land Kafka topics into Delta | Lightweight ingestion |
| `delta.universalFormat.enabledFormats = 'iceberg'` | Enable UniForm | Expose table to Iceberg clients |
| `DESCRIBE DETAIL` | See protocol versions/features | Compatibility checks |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| delta-rs for small, JVM-free workloads | You need large distributed MERGE performance |
| Kernel-based connector for a new engine | Rolling your own log reader |
| UniForm for mixed Delta/Iceberg estates | You need Iceberg-native features such as full write interop |

### 9. Common mistakes
- Writing from a non-Spark engine to S3 without a lock/conditional write → lost commits → configure the locking mechanism.
- Upgrading table features without checking all readers → older clients fail → inventory clients first.
- Assuming every connector supports every feature → wrong or failed reads → check the compatibility matrix.

### 10. 🎯 Interview kit
**30-second answer:** Delta is an open format — Parquet files plus a transaction log — so any engine that implements the protocol can use the same table; Kernel packages the protocol logic so connectors stay thin, and UniForm exposes the table to Iceberg readers.
**Structure a longer answer:** clarify (which engines?) → log replay and skipping → Kernel/UniForm → feature compatibility and storage atomicity → scenario (Flink writes, Trino queries).
**Likely follow-ups:** *Why does a connector need the protocol?* → to resolve live files correctly. *What does UniForm duplicate?* → only metadata, not data.
**Signals interviewers look for:** knowing the log is the interface, and that feature/protocol versions gate compatibility.

### 11. Check yourself
- [ ] Explain how a non-Spark engine finds the live files of a Delta table.
- [ ] Say what problem Delta Kernel solves.
- [ ] Describe what UniForm writes and what it avoids copying.
<!-- explainer:end -->

## References

- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Diving into the Delta Lake Ecosystem › Chapter 4. Diving into the Delta Lake Ecosystem
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Introduction to the Delta Lake Lakehouse Format › Delta Kernel
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Diving into the Delta Lake Ecosystem › Conclusion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Diving into the Delta Lake Ecosystem › Build the connector
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Successful Design Patterns › Delta and Flink in Harmony
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Stream Processing with Delta Shares › Delta Sharing Community Connectors
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — The Evolution of Data Architectures › Delta Connectors
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Diving into the Delta Lake Ecosystem › Apache Kafka in a Nutshell
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Compute Engines for Lakehouse Architectures › Ecosystem Support
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Diving into the Delta Lake Ecosystem › Apache Flink

