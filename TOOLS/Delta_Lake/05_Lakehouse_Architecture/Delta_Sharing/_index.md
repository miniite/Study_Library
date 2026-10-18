---
id: "TOOLS/Delta_Lake/05_Lakehouse_Architecture/Delta_Sharing"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Delta Sharing

**L4 Advanced** · [↑ Lakehouse Architecture and Sharing](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Delta Sharing is an open protocol that lets a provider share live Delta tables with any recipient — inside or outside their platform — via short-lived, signed file URLs, with no data copying.

### 1. The big picture
Traditionally, sharing data means exports, SFTP drops or replicated copies that go stale and escape governance. Delta Sharing keeps one copy of the data in the provider's storage and exposes it through a REST protocol. Recipients read it with pandas, Spark, Power BI, Tableau and others, without needing the provider's platform. It fits the lakehouse idea of open formats plus governance.

### 2. Core concepts and vocabulary
- **Provider** — the organisation that owns and shares the data.
- **Recipient** — the consumer of shared data.
- **Share** — a named, read-only collection of tables (and parts of them) the provider publishes.
- **Sharing server** — REST service that authenticates the recipient, authorises access and returns file URLs.
- **Profile file** — credentials (endpoint + bearer token) given to an open-sharing recipient.
- **Pre-signed URL** — short-lived storage URL for a Parquet file; the recipient downloads directly from cloud storage.
- **Databricks-to-Databricks sharing** — recipient is another workspace; uses a managed identity rather than a token file.
- **Partition filter / predicate hints** — recipient filters pushed to the server to limit files returned.

### 3. How it works, step by step
1. The provider creates a share and adds tables (optionally with partition filters, history, or CDF).
2. The provider creates a recipient and grants it the share; for open sharing a credential file is generated.
3. The recipient's client calls the sharing server, presenting the token and asking for table metadata and files at a version.
4. The server checks authorisation and returns the table schema plus a list of Parquet files as pre-signed URLs.
5. The client downloads the files directly from cloud storage and reads them; the server never streams the data itself.
6. Access can be revoked by the provider at any time; tokens may expire.

### 4. Worked example
```sql
-- Provider (Unity Catalog-style SQL)
CREATE SHARE retail_share;
ALTER SHARE retail_share ADD TABLE sales.orders;
CREATE RECIPIENT acme;               -- generates activation link / credential
GRANT SELECT ON SHARE retail_share TO RECIPIENT acme;
```
```python
# Recipient, open protocol with pandas
import delta_sharing
profile = "config.share"
print(delta_sharing.list_all_tables(delta_sharing.SharingClient(profile)))
df = delta_sharing.load_as_pandas(f"{profile}#retail_share.sales.orders")

# or Spark
df = spark.read.format("deltaSharing").load(f"{profile}#retail_share.sales.orders")
```
Result: the recipient sees a read-only table, always reflecting the latest committed version (or a specified `versionAsOf`). No copy is maintained by either party; storage and egress costs fall on the provider's cloud account unless a replication or cloud-specific arrangement is used.

### 5. Under the hood
The protocol defines a small set of REST endpoints (list shares/schemas/tables, query table version, query metadata, query table files). Returned file actions mirror Delta log concepts (file URL, size, stats, partition values), so clients can apply data skipping. With history sharing enabled, clients can read specific versions and use CDF to follow changes incrementally. Because data is fetched straight from object storage with pre-signed URLs, throughput scales with the cloud store, and the server only handles metadata.

### 6. Performance and design implications
- Egress charges can dominate for cross-cloud/region sharing; consider replicating to the recipient's region.
- Share only needed partitions; use partition filters per recipient for row-level scoping.
- Recipients should filter early (predicate pushdown) to download fewer files.
- Compact files (`OPTIMIZE`) so recipients download fewer, larger files.
- Sharing views or filtered data exposes governed subsets without duplicating tables.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `CREATE SHARE` / `ALTER SHARE … ADD TABLE` | define what is shared | provider setup |
| `CREATE RECIPIENT` | register consumer | onboarding |
| `GRANT SELECT ON SHARE … TO RECIPIENT` | authorise | grant access |
| `WITH HISTORY` / CDF on shared table | expose time travel / changes | incremental consumers |
| `delta_sharing.load_as_pandas` / `deltaSharing` format | read shared tables | recipient |
| Token expiry and rotation | limit credential lifetime | security hygiene |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Cross-organisation sharing with open client support | Data must be writable by recipients (it is read-only) |
| You want one governed copy, instant updates | Recipients are in another cloud/region and egress is costly |
| Mixed platform recipients (pandas, BI tools) | The recipient needs low-latency transactional access |

### 9. Common mistakes
- Emailing the credential file unprotected → anyone can read the shares → distribute securely, rotate tokens.
- Sharing entire raw tables → exposing sensitive columns → share a curated view or table.
- Ignoring egress costs → surprise bills → estimate volumes, consider replication.
- Not compacting → recipients download thousands of small files → run `OPTIMIZE` first.
- Assuming sharing includes write access → it's read-only.

### 10. 🎯 Interview kit
**30-second answer:** Delta Sharing is an open REST protocol for sharing live Delta tables without copying. The provider defines shares and recipients; the server returns pre-signed Parquet file URLs and recipients read directly from cloud storage with Spark, pandas or BI tools.

**Structure a longer answer:** clarify (who, where, what governance) → mechanism (shares, tokens, pre-signed URLs) → trade-offs (egress, read-only) → scenario (partner receives daily sales data).

**Likely follow-ups:**
- *Does the recipient need Databricks?* → No (open sharing).
- *Who pays egress?* → typically the provider.
- *How do recipients get changes?* → versions or CDF.
- *How to limit rows?* → partition filters or shared views.

**Signals interviewers look for:** open protocol, no-copy, security of credentials.

### 11. Check yourself
- [ ] Walk through the request flow from client to file download.
- [ ] Set up a share and recipient.
- [ ] Explain why data bypasses the sharing server.
- [ ] List three ways to restrict what a recipient sees.
<!-- explainer:end -->

## References

- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Delta Sharing › Delta Sharing Under the Hood
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Delta Sharing › Open Source Delta Sharing
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Chapter 14. Data Sharing with the Delta Sharing Protocol › Delta Sharing Server
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Chapter 14. Data Sharing with the Delta Sharing Protocol › The Basics of Delta Sharing
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Introduction to Lakehouse Architecture › Data sharing
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Data Sharing and Collaboration › Data Sharing and Publishing with Delta Sharing
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — List All Tables in Share
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Using the REST APIs
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Delta Sharing › Conclusion
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — List All Tables in Share › Delta Sharing Clients

