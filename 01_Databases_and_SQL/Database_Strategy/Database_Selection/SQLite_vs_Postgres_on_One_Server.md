---
id: "01_Databases_and_SQL/Database_Strategy/Database_Selection/SQLite_vs_Postgres_on_One_Server"
level: 4
type: "concept"
topic: "01_Databases_and_SQL/Database_Strategy/Database_Selection"
tools: ["PostgreSQL"]
---

# SQLite vs Postgres on One Server

**L4 Advanced** · [↑ Database Selection](<_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** On a single small server SQLite can be several times faster than Postgres because it runs *inside* your app (no network/process hop, no CPU contest) — but much of that lead comes from relaxed durability, and it disappears once you demand an fsync per write or need more than one app server.

### 1. The big picture

A benchmark (shared in a video; treat the numbers as one anecdotal data point, not a vendor-grade study) had Claude Code build the same **link shortener** twice — one on SQLite, one on Postgres — and ran both on a **$5 server with one CPU**, same data, "normal" traffic (mostly clicks = reads, a few link creations = writes).

| Workload | SQLite | Postgres |
|---|---|---|
| Read-heavy (mostly clicks) | ~5,000 req/s | ~1,000 req/s |
| Write-heavy (mostly new links), default SQLite durability | ~2,500 req/s | ~700 req/s |
| Write-heavy, SQLite forced to sync every write (like Postgres) | ~400 req/s | ~700 req/s → **Postgres wins** |

The lesson is not "SQLite beats Postgres." It is: **architecture and durability settings decide the result, not the brand.** Compare engines under the *same* guarantees and the *same* deployment shape.

This note sits in *Database Strategy → Database Selection* as a concrete instance of "model the workload, then pick the engine" ([Choosing a Database for the Workload](<Choosing_a_Database_for_the_Workload.md>)).

### 2. Core concepts and vocabulary

- **Embedded (in-process) database** — the engine is a library linked into your app; the "database" is a file. SQLite.
- **Client–server database** — a separate server process owns the data; apps talk to it over a socket/protocol. Postgres.
- **IPC / network round trip** — serialize query → send → parse/plan/execute → serialize result → send back → deserialize. Cost exists even over localhost.
- **Durability** — a committed write survives a crash/power loss. Requires the data to be **fsync**-ed to stable storage before acknowledging.
- **fsync** — OS call forcing buffered data onto disk; the slow part of a durable write.
- **WAL (write-ahead log)** — append changes to a log first, apply to data files later; both engines use one.
- **Single-writer** — SQLite allows many concurrent readers but one writer at a time (per database file).
- **Horizontal scaling** — adding more app servers; needs a database they can all reach.

### 3. How it works, step by step

**Why SQLite wins the read-heavy test (the video's explanation):**

1. *Postgres path:* app → driver → socket → Postgres backend process → parse/plan/execute → result serialized → socket → driver → app. Several copies and context switches per query.
2. *SQLite path:* app calls a function in its own process; pages are read straight from the file / OS page cache. No serialization, no socket, no second process.
3. *One CPU:* app and Postgres compete for the same core; every query costs CPU in **both** processes. SQLite has only one process to feed.
4. A link-shortener click is a tiny primary-key lookup, so the **fixed per-query overhead dominates** — exactly where SQLite's design removes the most cost.

**Why the write-heavy result flips:**

1. By default SQLite (commonly in WAL mode with relaxed sync) does **not** fsync on every commit → the OS may still hold the last few writes in memory → a sudden crash/power loss can **lose the most recent writes** (the video's claim; the database file itself stays consistent in WAL mode, you lose the tail).
2. Postgres acknowledges a commit only after its WAL record is fsynced (default `synchronous_commit = on`), and can group several concurrent commits into one fsync.
3. Force SQLite to fsync each write and its throughput falls from ~2,500 to ~400 req/s; Postgres' ~700 now wins.

### 4. Worked example

Same URL shortener, two connection styles:

```python
# SQLite — in-process, no server to run
import sqlite3
db = sqlite3.connect("links.db")
db.execute("PRAGMA journal_mode = WAL")      # readers don't block the writer
db.execute("PRAGMA synchronous = NORMAL")    # fast; may lose last commits on power loss
# db.execute("PRAGMA synchronous = FULL")    # fsync per commit: durable, much slower writes

def resolve(code):
    row = db.execute("SELECT url FROM links WHERE code = ?", (code,)).fetchone()
    return row[0] if row else None
```

```python
# Postgres — separate server, network hop on every call
import psycopg
conn = psycopg.connect("host=localhost dbname=links user=app")
def resolve(code):
    with conn.cursor() as cur:
        cur.execute("SELECT url FROM links WHERE code = %s", (code,))
        row = cur.fetchone()
    return row[0] if row else None
```

The query text is identical; the cost around it is not. And the fair-comparison knob is `synchronous = FULL` (SQLite) ↔ `synchronous_commit = on` (Postgres).

### 5. Under the hood

- **Where the time goes for a PK lookup:** the B-tree descent is microseconds; protocol encode/decode, syscalls and context switches can be larger than the lookup itself. In-process removes them.
- **Durability is a latency budget.** A durable commit costs at least one fsync (hundreds of µs on SSD, milliseconds on cheap disks). A relaxed commit costs a memory write. That ~6× write gap (2,500 → 400) is mostly the fsync.
- **Group commit** lets Postgres amortize one fsync over many concurrent commits, so its durable throughput degrades less under concurrency.
- **SQLite concurrency:** WAL mode = unlimited readers + one writer; writers queue (`SQLITE_BUSY` unless a busy timeout is set). Fine for one app process at modest write rates; a hard ceiling otherwise.
- **Network filesystems:** SQLite file locking is unreliable over NFS/SMB — the file must live on local disk for one host.
- *(Added context, not from the source: figures vary hugely with disk, driver, connection pooling and payload; a pooled, prepared-statement Postgres setup narrows the read gap.)*

### 6. Performance and design implications

- Single box, one app process, read-mostly, loss of the last few writes tolerable → SQLite is a legitimate production choice and removes an entire service to run.
- Need *Postgres-level* durability → compare at equal fsync settings; the speed advantage largely vanishes for writes.
- More than one app server → they cannot share a SQLite file safely; a shared network database (Postgres) becomes the natural fit.
- Many concurrent writers, long transactions, rich types/extensions, row-level security, replication, online schema changes → Postgres.
- Ops simplicity cuts both ways: SQLite has nothing to patch or monitor, but backups must be done properly (`.backup` / `VACUUM INTO` / Litestream-style replication), not by copying a live file.

### 7. Commands and settings you should know

| Setting | Engine | What it does | When to use |
|---|---|---|---|
| `PRAGMA journal_mode=WAL` | SQLite | Readers don't block writer; fewer fsyncs | Almost always for web apps |
| `PRAGMA synchronous=NORMAL` | SQLite | Fewer fsyncs; may lose last commits on power loss (not corrupt) | Speed over last-write durability |
| `PRAGMA synchronous=FULL` | SQLite | fsync on commit | Can't lose acknowledged writes |
| `PRAGMA busy_timeout=5000` | SQLite | Wait instead of failing when the writer lock is held | Concurrent requests |
| `synchronous_commit = on` | Postgres | Ack only after WAL fsync (default) | Durable commits |
| `synchronous_commit = off` | Postgres | Ack before flush; can lose last ~ms of commits, no corruption | Fair "relaxed" comparison / low-value writes |
| `.backup`, `VACUUM INTO` | SQLite | Consistent online copy | Backups |

### 8. Trade-offs and decisions

| Choose SQLite when | Choose Postgres when |
|---|---|
| One server, one app, first/early product | App runs on several servers or containers |
| Read-heavy, small writes, low operational budget | Cannot lose any acknowledged write at high write rate |
| Embedded/edge/desktop/mobile or tooling | Many concurrent writers or long transactions |
| Simple schema, few extensions | Need replication, HA, extensions, fine-grained roles, rich types |
| Data fits on one local disk | Data/traffic expected to outgrow one machine |

Graduation trigger to record in your decision log: **"move to Postgres when we add a second app server or when losing a single write becomes unacceptable."**

### 9. Common mistakes

- Comparing SQLite (relaxed sync) to Postgres (durable) and calling it a speed win → unfair test → match `synchronous` / `synchronous_commit`.
- Running SQLite in default rollback-journal mode for a web app → readers block → enable WAL.
- Putting the SQLite file on a network share or sharing it between app servers → corruption/lock failures → local disk, one host, or move to a server DB.
- Copying a live `.db` file as a "backup" → inconsistent copy → use the online backup API.
- Generalizing a one-CPU, tiny-row benchmark to big hardware, large rows or analytics → different bottlenecks.
- Choosing Postgres "because everyone does" for a single-box hobby app → needless ops surface (see [Choosing a Database for the Workload](<Choosing_a_Database_for_the_Workload.md>)).

### 10. 🎯 Interview kit

**30-second answer:** "SQLite is embedded, so a query is a function call in the app's process — no network hop, no second process fighting for the CPU — which makes it several times faster for small read-heavy workloads on one box. Its write speed comes partly from relaxed durability; force an fsync per write and Postgres catches up or wins. And SQLite is single-writer and tied to one host, so once I need multiple app servers or zero data loss at high write rates, I move to Postgres."

**Likely follow-ups:**
- *Is SQLite safe for production?* → yes for the right shape: one host, WAL mode, proper backups, modest write concurrency.
- *Can SQLite lose data?* → with relaxed sync a crash can drop the latest commits, but the file stays consistent; with `FULL` it won't.
- *Why not just pool connections to Postgres?* → helps, but each query still crosses a process boundary.
- *When would you migrate?* → second app server, writer contention (`SQLITE_BUSY`), durability or HA requirements, need for Postgres features.
- *How would you benchmark fairly?* → same hardware, same data, same durability settings, realistic read/write mix, pooled prepared statements, report percentiles.

**Signals interviewers look for:** equal-guarantees comparison, understanding of fsync/WAL, and a clear scale-out trigger.

### 11. Check yourself

- [ ] Explain why a Postgres query is slower than SQLite even on the same machine.
- [ ] Name the setting that made SQLite's write lead disappear, and what it trades.
- [ ] State why SQLite can't be shared by several app servers.
- [ ] Write the graduation trigger from SQLite to Postgres.
- [ ] Describe a fair SQLite-vs-Postgres benchmark.
<!-- explainer:end -->

## Implementations (tools)

- [PostgreSQL](<../../../TOOLS/PostgreSQL/_index.md>)

## Related concepts

- [Choosing a Database for the Workload](<Choosing_a_Database_for_the_Workload.md>) *(Database Selection)*
- [Database Cost Optimization](<../Cost_Optimization/Database_Cost_Optimization.md>) *(Cost Optimization)*
- [Database Vendor and Platform Choices](<../Vendor_and_Tooling/Database_Vendor_and_Platform_Choices.md>) *(Vendor and Tooling)*
- [Replica Lag and Read-Your-Writes](<../../../TOOLS/PostgreSQL/PostgreSQL_Platform/Replica_Lag_and_Read_Your_Writes.md>) *(PostgreSQL Platform)*

## References

- Video summary (benchmark of a Claude Code–built link shortener on SQLite vs Postgres, $5 / 1-CPU server) — numbers are approximate and as reported; durability/WAL details marked as such are added context.
