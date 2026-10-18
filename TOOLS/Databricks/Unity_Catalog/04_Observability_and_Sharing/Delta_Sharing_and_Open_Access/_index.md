---
id: "TOOLS/Databricks/Unity_Catalog/04_Observability_and_Sharing/Delta_Sharing_and_Open_Access"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Delta Sharing, Open Access and OSS Unity Catalog

**L4 Advanced** · [↑ Observability, Discovery and Sharing](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** In Unity Catalog, Delta Sharing lets you publish governed tables to other Databricks accounts or any open-protocol client, while open APIs let external engines read UC-governed data — all without copying it.

### 1. The big picture
Data crosses boundaries: to partners, other business units, other clouds, or non-Databricks tools. UC integrates sharing into the same governance model: shares and recipients are securables, access is granted and audited, and you decide whether recipients get a token (open sharing) or a native Databricks-to-Databricks connection. (The open protocol itself is covered in the Delta Lake sharing lesson; this one focuses on UC administration.)

### 2. Core concepts and vocabulary
- **Share** — named collection of assets (tables, views, volumes, notebooks, models).
- **Recipient** — consumer identity; *open* (token / OIDC) or *Databricks-to-Databricks* (D2D, via sharing identifier).
- **Provider** — the sharing organisation; **catalog from share** — recipient's mounted read-only catalog in D2D.
- **Partition filters / dynamic views** — restrict rows per recipient.
- **History sharing** — time travel / CDF for recipients.
- **Lakehouse Federation** — query external databases through UC connections (the inverse direction).
- **Open APIs / external access** — Unity Catalog REST / Iceberg REST endpoints for external engines.
- **Egress** — cloud transfer costs for cross-region/cloud sharing.
- **Clean Rooms** — privacy-preserving collaboration over shared data.
- **Marketplace** — listing and discovering data products.

### 3. How it works, step by step
1. Provider admin creates a **share** and adds assets.
2. Creates a **recipient**: D2D uses the recipient metastore's sharing identifier; open recipients get an activation link/credential.
3. Grants `SELECT` on the share to the recipient.
4. Recipient D2D: creates a catalog from the provider's share and queries with normal governance; open recipients read via the protocol with Spark, pandas, BI tools.
5. Provider monitors access in audit logs and can revoke any time.
6. Optionally restrict rows with partition filters or share views.

### 4. Worked example
```sql
-- provider
CREATE SHARE partner_sales COMMENT 'Daily sales for partners';
ALTER SHARE partner_sales ADD TABLE prod.gold.daily_sales WITH HISTORY;
ALTER SHARE partner_sales ADD TABLE prod.gold.daily_sales PARTITION (region = 'EU') AS prod.gold.daily_sales_eu;

CREATE RECIPIENT acme USING ID 'azure:westeurope:<metastore-uuid>';   -- D2D
GRANT SELECT ON SHARE partner_sales TO RECIPIENT acme;

-- recipient side (D2D)
CREATE CATALOG partner_data USING SHARE provider_corp.partner_sales;
SELECT * FROM partner_data.gold.daily_sales_eu;
```
Reading it: ACME mounts the share as a read-only catalog and queries it like local data, including time travel since history is shared. No copies exist on either side.

### 5. Under the hood
Sharing uses the Delta Sharing protocol: the provider's server authorises requests and returns pre-signed URLs, so recipients read directly from provider storage. D2D adds trust via metastore identifiers and avoids token files. For external engines reading UC tables, UC issues temporary credentials and exposes catalog metadata through REST/Iceberg endpoints, subject to external-access settings that admins must enable per metastore/table.

### 6. Performance and design implications
- Compact and cluster shared tables; recipients' query speed depends on your layout.
- Cross-region/cloud sharing incurs egress — consider replication or regional shares.
- Share curated gold data, not raw bronze; expose only needed columns via views.
- Track recipients' usage in audit; rotate tokens for open recipients.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `CREATE SHARE` / `ALTER SHARE ADD …` | define content | provider |
| `CREATE RECIPIENT` | register consumer | onboarding |
| `GRANT SELECT ON SHARE … TO RECIPIENT` | authorise | access |
| `CREATE CATALOG … USING SHARE` | consume D2D | recipient |
| `WITH HISTORY` / partition filter | scope data | time travel, row limits |
| External data access setting | allow outside engines | open ecosystem |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| D2D — recipient uses Databricks | Recipient is on another platform (open sharing) |
| Open sharing — any tool | Need tight identity integration (D2D is stronger) |
| Share a view — column/row control | Sharing raw tables with sensitive columns |

### 9. Common mistakes
- Sharing raw tables with PII → exposure → curated views.
- Unprotected token files → leak → secure delivery, rotation, expiry.
- Ignoring egress costs.
- Expecting write access → shares are read-only.
- No monitoring of recipient access.

### 10. 🎯 Interview kit
**30-second answer:** UC treats shares and recipients as governed objects. D2D recipients mount a share as a read-only catalog; open recipients use tokens. Data is read directly from provider storage with no copies, and access is audited and revocable.

**Structure a longer answer:** provider setup → recipient types → scoping → costs and security → monitoring.

**Likely follow-ups:** *D2D vs open?* *Restrict rows?* *Federation vs sharing?*

**Signals interviewers look for:** governance of external access.

### 11. Check yourself
- [ ] Create a share and D2D recipient.
- [ ] Limit a recipient to one region's rows.
- [ ] Compare sharing and federation.
- [ ] List security and cost considerations.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Open Access › Catalog Interoperability
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Open Access › External Access
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Data Sharing and Collaboration › Simplicity
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Open Access › Open Source Unity Catalog
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › Unity Catalog
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Open Access › Chapter 9. Open Access
- *Delta Lake: Up and Running* — Bennie Haelen, Dan Davis — Delta Sharing › Chapter 9. Delta Sharing
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Open Access › Unity and Iceberg REST Catalog
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Access Controls and Permissions Model › Advanced Access Controls
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — O

