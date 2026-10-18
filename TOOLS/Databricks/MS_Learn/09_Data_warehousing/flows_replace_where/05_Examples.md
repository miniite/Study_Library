---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/flows_replace_where/05_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# REPLACE WHERE flows for standalone streaming tables - Examples

[← Incremental refresh](<04_Incremental_refresh.md>) · [overview ↑](<_index.md>) · section 5/5 of [REPLACE WHERE flows for standalone streaming tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use REPLACE WHERE flows to recompute and overwrite a specific subset of a standalone streaming table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/flows-replace-where); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following examples show common REPLACE WHERE flow patterns.

### Example 1: Keep historical aggregates from a limited-retention source

This example maintains daily aggregates indefinitely, even after raw data ages out of the source table (3-day retention):

```sql
CREATE OR REFRESH STREAMING TABLE events_agg
FLOW REPLACE WHERE date >= date_add(current_date(), -3) BY NAME
SELECT
  date,
  key,
  SUM(val) AS agg
FROM events_raw
GROUP BY ALL;
```

### Example 2: Prevent recomputation when a dimension table changes

This example keeps historical fact rows unchanged when dimension attributes change:

```sql
CREATE OR REFRESH STREAMING TABLE fact_dim_join
FLOW REPLACE WHERE date >= date_add(current_date(), -1) BY NAME
SELECT
  f.date,
  f.user_id,
  d.region,
  f.revenue
FROM fact_table f
JOIN dim_users d
  ON f.user_id = d.user_id;
```

If a user's region changes, only recent rows are recomputed. Historical rows retain the region value at the time they were written.

### Example 3: Add a new metric without recomputing full history

This example shows how to evolve a table definition and backfill only a targeted range:

1. Define the initial table:

   ```sql
   CREATE OR REFRESH STREAMING TABLE clickstream_daily
   FLOW REPLACE WHERE event_date >= date_add(current_date(), -7) BY NAME
   SELECT
     event_date,
     page_id,
     COUNT(*) AS clicks
   FROM clickstream_raw
   GROUP BY ALL;
   ```
2. Update the query to add `uniq_users`:

   ```sql
   CREATE OR REFRESH STREAMING TABLE clickstream_daily
   FLOW REPLACE WHERE event_date >= date_add(current_date(), -7) BY NAME
   SELECT
     event_date,
     page_id,
     COUNT(*) AS clicks,
     COUNT(DISTINCT user_id) AS uniq_users
   FROM clickstream_raw
   GROUP BY ALL;
   ```

   Rows older than the 7-day window contain `NULL` for `uniq_users`.

### Example 4: Iterate on a small window before backfilling full history

This example shows how to validate query logic on a small data window before processing the full historical range.

Start with a short window to validate metrics and iterate on business logic with lower compute costs:

```sql
CREATE OR REFRESH STREAMING TABLE revenue_attribution
FLOW REPLACE WHERE event_date >= date_add(current_date(), -7) BY NAME
SELECT
  event_date,
  campaign_id,
  SUM(revenue) AS total_revenue
FROM marketing_events
GROUP BY ALL;
```

A short window recomputes only the last 7 days on each refresh, so revise the query as many times as needed before committing to a full historical run.

Once the query is finalized, use DML to backfill the full historical range:

```sql
INSERT INTO revenue_attribution
SELECT
  event_date,
  campaign_id,
  SUM(revenue) AS total_revenue
FROM marketing_events
WHERE event_date < date_add(current_date(), -7)
GROUP BY ALL;
```
