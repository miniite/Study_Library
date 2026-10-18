---
id: "TOOLS/Databricks/Unity_Catalog/04_Observability_and_Sharing/Data_Quality_and_Monitoring"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# Data Quality and Lakehouse Monitoring

**L4 Advanced** · [↑ Observability, Discovery and Sharing](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** Data quality monitoring combines constraints and expectations at write time with lakehouse monitoring that profiles tables over time and flags drift, freshness and completeness problems.

### 1. The big picture
Governance is empty if the data is wrong. Quality has two layers: *prevent* bad data entering (constraints, expectations) and *detect* problems that slip through or emerge over time (profiling, anomaly and drift detection, freshness checks). Unity Catalog provides both and ties them to ownership and alerts.

### 2. Core concepts and vocabulary
- **Delta constraints** — `NOT NULL` and `CHECK` enforced at write; violating writes fail.
- **DLT expectations** — pipeline rules with warn / drop / fail actions.
- **Data quality dimensions** — accuracy, completeness, consistency, timeliness, uniqueness, validity.
- **Lakehouse monitoring** — managed profiling of a table that computes metric tables and dashboards.
- **Monitor types** — snapshot, time series, inference (ML).
- **Profile / drift metrics** — statistics per column and slice; comparison to baseline or previous windows.
- **Freshness / completeness** — last update time, row count trends.
- **Anomaly detection** — automatic detection of unusual freshness/volume.
- **Quarantine** — table for rejected records.
- **SLA / SLO** — agreed quality and timeliness targets.

### 3. How it works, step by step
1. Define rules where data is created: `CHECK` constraints, DLT expectations, schema enforcement.
2. Route violators to quarantine (drop + record) instead of silently losing them.
3. Create a monitor on important tables: choose type, schedule, slicing columns.
4. The monitor job computes profile and drift metrics into tables and generates a dashboard.
5. Define alerts (SQL alerts) on key metrics: null fraction, row-count drop, freshness lag.
6. Owners triage, fix root cause upstream, and record the incident.
7. Use lineage to identify affected downstream assets.

### 4. Worked example
```sql
ALTER TABLE prod.silver.orders ADD CONSTRAINT positive_amount CHECK (amount > 0);
ALTER TABLE prod.silver.orders ALTER COLUMN order_id SET NOT NULL;
```
```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.catalog import MonitorTimeSeries
w = WorkspaceClient()
w.quality_monitors.create(
    table_name="prod.silver.orders",
    assets_dir="/Shared/monitors/orders",
    output_schema_name="prod.monitoring",
    time_series=MonitorTimeSeries(timestamp_col="order_ts", granularities=["1 day"]),
)
```
```sql
-- alert query: completeness
SELECT window.start, null_fraction FROM prod.monitoring.orders_profile_metrics
WHERE column_name = 'customer_id' AND null_fraction > 0.01;
```
Reading it: constraints stop obviously invalid rows; the monitor tracks per-day statistics; the alert fires when `customer_id` nulls exceed 1%.

### 5. Under the hood
Constraints are checked as part of the write commit and recorded in table properties. Monitors run as scheduled jobs that read the table (or the change feed) and write profile and drift metric Delta tables plus a dashboard; they depend on columns such as timestamps for windowing. Anomaly detection learns typical arrival and volume patterns from table history. All outputs are ordinary UC tables, so they can be governed, queried and alerted on.

### 6. Performance and design implications
- Checks on write add small cost; put heavy statistics in monitors, not in the write path.
- Monitor critical tables (gold, shared products), not everything.
- Slice by business dimensions (region, source) to find localised problems.
- Prefer failing fast at bronze→silver boundaries; quarantine rather than drop silently.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `ADD CONSTRAINT … CHECK` / `NOT NULL` | write-time validation | curated tables |
| DLT `EXPECT` | pipeline rules | declarative pipelines |
| Lakehouse monitoring (quality monitor) | profile + drift | critical tables |
| SQL alerts | notify | thresholds |
| Quarantine tables | keep rejects | audit and repair |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Hard constraints — invalid data must never land | Source frequently sends bad data and downstream must continue (quarantine) |
| Monitors — evolving data/ML features | Static reference data |
| Alerts to owners | Alert fatigue from too many thresholds |

### 9. Common mistakes
- Only monitoring, no prevention → bad data lands first.
- Only prevention, no monitoring → drift unnoticed.
- Dropping rows silently → invisible data loss → quarantine and count.
- No owners on alerts → ignored → assign stewards.
- Monitoring every table → cost and noise → prioritise.

### 10. 🎯 Interview kit
**30-second answer:** Prevent with constraints and pipeline expectations, detect with monitors that profile tables and compare windows for drift, freshness and completeness, and alert owners. Quarantine bad rows and use lineage to find the blast radius.

**Structure a longer answer:** dimensions → prevention → detection → alerting → incident handling.

**Likely follow-ups:** *Warn, drop or fail?* *Detect silent schema drift?* *Freshness SLA?*

**Signals interviewers look for:** layered approach with ownership.

### 11. Check yourself
- [ ] Add constraints and a quarantine path.
- [ ] Create a monitor and an alert.
- [ ] Choose warn/drop/fail for three rules.
- [ ] Use lineage to scope an incident.
<!-- explainer:end -->

## References

- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › The Profiles
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Data (and AI) Governance and Security in Lakehouse Architecture › Data and ML Model Quality
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Lakehouse Monitoring
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Lakehouse in the Real World › Data Quality and Handling Sensitive Data
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › The Baseline Table
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Metadata Management, Data Flow, and Lineage › Monitoring and Alerting
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Observability and Discoverability › Data Quality Monitoring
- *Delta Lake: The Definitive Guide* — Denny Lee et al. — Foundations of Lakehouse Governance and Security › Data Products in the Lakehouse
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — Lakehouse in the Real World › Delivery References
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — B

