---
id: "01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/SQL_Business_Patterns_Playbook"
level: 3
type: "concept"
topic: "01_Databases_and_SQL/SQL_Language/SQL_Fundamentals"
tools: []
---

# SQL Business Patterns Playbook (dialect-neutral)

[↑ SQL Fundamentals](<_index.md>) · Companion to [Gaps and Islands](<Gaps_and_Islands.md>)

> **In one line:** Almost every "business" SQL question is one of ~15 reusable shapes. Read the trigger words, pick the shape, build it in CTE layers (clean → mark → group → aggregate), then run the edge-case checklist.

All code uses **ANSI SQL** (CTEs, window functions, `CASE`, `COALESCE`) so it runs on SQL Server, PostgreSQL, MySQL 8+, Oracle, Snowflake, BigQuery with only the small swaps in section 3.

---

## 1. The algorithm (use this on every question)

1. **Fix the grain.** Finish the sentence: "One output row = one ___ (per customer / per day / per streak)". Most wrong answers come from a wrong grain.
2. **Match trigger words to a pattern** (table in section 2).
3. **Pick the building block**:
   - need a value from *another row of the same table* → **window function** (`LAG`, `LEAD`, `ROW_NUMBER`, running `SUM`)
   - need to *collapse* rows → `GROUP BY` (+ `CASE` inside the aggregate for pivots)
   - need to *compare two sets* → `JOIN` / `EXISTS` / `NOT EXISTS`
   - need to *walk levels* → recursive CTE
4. **Build in layers**, one idea per CTE: `clean` (dedupe, filter, normalize) → `mark` (flags, row numbers, LAG) → `group` (turn flags into a group key) → `final` (aggregate / filter / rank). Never put two ideas in one step.
5. **Run the checklist**: duplicates? NULLs? ties? first/last row (LAG is NULL)? empty groups (needs outer join)? time zone? did a join multiply rows (compare `COUNT(*)` before/after)?

### The islands-and-gaps algorithm, generalized

Goal: find *runs* of adjacent rows.

```
1. Define "adjacent": next integer? next day? within 30 min? same status?
2. Make the data one row per entity per position (dedupe).
3. Choose the key:
   a) Adjacent = +1 step         -> key = position_number - ROW_NUMBER()
   b) Adjacent = same value      -> key = ROW_NUMBER() - ROW_NUMBER() OVER (PARTITION BY value)
   c) Adjacent = any rule/threshold -> flag = 1 when run STARTS (rule fails vs LAG);
                                       key  = running SUM(flag)
4. GROUP BY entity, key   ->  MIN = start, MAX = end, COUNT = length
5. Gaps = the space between one island's end and the next island's start (LEAD).
```

**Portability trick:** the only non-portable part is date arithmetic. Join to a calendar table with an integer `day_number` and every date problem becomes an integer problem (`day_number - rn`), identical on every database. Method (c) needs only a comparison, so it is already portable if you compare `day_number` values.

```sql
-- Portable streaks: dim_date(day_date, day_number) is a calendar table, day_number = 1,2,3...
WITH d AS (
  SELECT DISTINCT a.user_id, c.day_number
  FROM   activity a JOIN dim_date c ON c.day_date = a.activity_date
), r AS (
  SELECT user_id, day_number,
         day_number - ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY day_number) AS grp
  FROM d
)
SELECT user_id, MIN(day_number) AS first_day, MAX(day_number) AS last_day, COUNT(*) AS streak_days
FROM r GROUP BY user_id, grp;
```

---

## 2. Trigger word -> pattern map

| The business asks... | Pattern | Core tool |
|---|---|---|
| "consecutive days", "streak", "outage window", "downtime", "session" | **1. Islands & gaps** | `rn` delta / LAG flag + running SUM |
| "top 3 per category", "best product in each region" | **2. Top-N per group** | `ROW_NUMBER/RANK/DENSE_RANK` |
| "running total", "cumulative", "YTD", "moving 7-day average" | **3. Running / moving** | `SUM() OVER (... ROWS ...)` |
| "vs last month", "growth %", "YoY", "change since previous" | **4. Period-over-period** | `LAG` |
| "latest record per customer", "remove duplicates" | **5. Dedup / latest-per-key** | `ROW_NUMBER() ... = 1` |
| "funnel", "conversion", "drop-off between steps" | **6. Funnel** | conditional aggregation |
| "retention", "cohort", "came back in week N" | **7. Cohort retention** | first-event CTE + join |
| "one column per month/category", "pivot", "report layout" | **8. Pivot** | `SUM(CASE WHEN ...)` |
| "customers who bought ALL of...", "every", "at least one of each" | **9. Relational division** | `GROUP BY ... HAVING COUNT(DISTINCT) = N` |
| "never ordered", "no activity", "not in" | **10. Anti-join** | `NOT EXISTS` / `LEFT JOIN ... IS NULL` |
| "org chart", "manager chain", "bill of materials", "all descendants" | **11. Hierarchy** | recursive CTE |
| "price as of date", "which version was valid then", "history table" | **12. As-of / SCD2 join** | range join `valid_from <= d < valid_to` |
| "median", "p95", "quartile", "bucket customers" | **13. Distribution** | `NTILE`, `PERCENT_RANK`, percentile |
| "80/20", "which products make 80% of revenue", "ABC class" | **14. Pareto** | cumulative share window |
| "peak concurrent users", "overlapping bookings", "rooms needed" | **15. Concurrency / overlap** | +1/-1 events + running SUM |
| "bought together", "pairs", "co-occurrence" | **16. Basket analysis** | self-join with `a < b` |
| "compare two systems", "what's missing in either side" | **17. Reconciliation** | `FULL OUTER JOIN` |
| "zero-fill missing days", "show days with no sales" | **18. Calendar spine** | `calendar LEFT JOIN facts` |

---

## 3. Dialect swaps (the only things that change)

| Need | ANSI / PostgreSQL | SQL Server | MySQL 8 | Oracle |
|---|---|---|---|---|
| Add n days | `d + n * INTERVAL '1 day'` (date: `d + n`) | `DATEADD(DAY, n, d)` | `DATE_ADD(d, INTERVAL n DAY)` | `d + n` |
| Days between a and b | `b - a` (dates) | `DATEDIFF(DAY, a, b)` | `DATEDIFF(b, a)` | `b - a` |
| Truncate to month | `DATE_TRUNC('month', d)` | `DATETRUNC(month, d)` (2022+) or `DATEFROMPARTS(YEAR(d),MONTH(d),1)` | `DATE_FORMAT(d,'%Y-%m-01')` | `TRUNC(d,'MM')` |
| Limit rows | `FETCH FIRST n ROWS ONLY` (also `LIMIT n`) | `TOP (n)` or `OFFSET/FETCH` | `LIMIT n` | `FETCH FIRST n ROWS ONLY` |
| Median | `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x)` | `PERCENTILE_CONT(0.5) WITHIN GROUP (...) OVER (...)` | no built-in, use `ROW_NUMBER` | `MEDIAN(x)` |
| Sequence of dates | `generate_series` / recursive CTE | recursive CTE / calendar table | recursive CTE | `CONNECT BY` / recursive CTE |

Rule of thumb: put date math behind a **calendar table** and the rest of your SQL stays portable.

---

## 4. The patterns

Sample tables used below: `orders(order_id, customer_id, order_date, amount, product_id, category, region)`, `events(user_id, event_ts, event_type)`.

### 1. Islands & gaps — streaks, sessions, outages
*Business:* longest login streak, machine downtime windows, employee employment stints, sessions. See [Gaps and Islands](<Gaps_and_Islands.md>) for all variants. Session version (threshold rule, method c):

```sql
WITH m AS (
  SELECT user_id, event_ts,
         CASE WHEN LAG(event_ts) OVER (PARTITION BY user_id ORDER BY event_ts) IS NULL
                OR <minutes between previous and current> > 30
              THEN 1 ELSE 0 END AS new_session          -- <...> = dialect swap from section 3
  FROM events
), s AS (
  SELECT *, SUM(new_session) OVER (PARTITION BY user_id ORDER BY event_ts
                                   ROWS UNBOUNDED PRECEDING) AS session_id
  FROM m
)
SELECT user_id, session_id, MIN(event_ts) AS started, MAX(event_ts) AS ended, COUNT(*) AS events
FROM s GROUP BY user_id, session_id;
```

### 2. Top-N per group
*Business:* top 3 products per category by revenue. Pick the ranking function by tie policy: `ROW_NUMBER` = exactly N rows, `RANK` = ties share a rank and leave holes, `DENSE_RANK` = ties share, no holes ("3rd highest salary").

```sql
WITH t AS (
  SELECT category, product_id, SUM(amount) AS revenue,
         DENSE_RANK() OVER (PARTITION BY category ORDER BY SUM(amount) DESC) AS rnk
  FROM orders GROUP BY category, product_id
)
SELECT * FROM t WHERE rnk <= 3;
```
Window functions run *after* `GROUP BY`, so ranking an aggregate in the same `SELECT` is legal; you cannot filter on `rnk` in the same level, hence the CTE.

### 3. Running totals and moving averages
```sql
SELECT order_date, SUM(amount) AS daily,
       SUM(SUM(amount)) OVER (ORDER BY order_date ROWS UNBOUNDED PRECEDING) AS running_total,
       AVG(SUM(amount)) OVER (ORDER BY order_date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS ma_7_rows
FROM orders GROUP BY order_date;
```
Always write `ROWS`, not the default `RANGE` (ties and speed). `ma_7_rows` is a 7-*row* average: if days can be missing, join a calendar spine first (pattern 18) so 7 rows = 7 days. YTD: add `PARTITION BY` the year.

### 4. Period-over-period (MoM, YoY)
```sql
WITH m AS (
  SELECT <month_start(order_date)> AS month, SUM(amount) AS revenue FROM orders GROUP BY 1
)
SELECT month, revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
       (revenue - LAG(revenue) OVER (ORDER BY month)) * 1.0
         / NULLIF(LAG(revenue) OVER (ORDER BY month), 0) AS growth_pct
FROM m;
```
Use `LAG(revenue, 12)` for YoY only if no month is missing; otherwise self-join on `month = prev_month`. `NULLIF` prevents divide-by-zero.

### 5. Dedup / latest record per key
```sql
SELECT * FROM (
  SELECT c.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY updated_at DESC, id DESC) AS rn
  FROM customers c
) x WHERE rn = 1;
```
Add a tiebreaker column so the result is deterministic.

### 6. Funnel / conversion
```sql
SELECT COUNT(DISTINCT CASE WHEN event_type = 'visit'    THEN user_id END) AS visited,
       COUNT(DISTINCT CASE WHEN event_type = 'signup'   THEN user_id END) AS signed_up,
       COUNT(DISTINCT CASE WHEN event_type = 'purchase' THEN user_id END) AS purchased
FROM events;
```
This counts users who did each step ever. If steps must happen *in order*, compute each user's first timestamp per step (`MIN(CASE WHEN ... THEN event_ts END)`) and require `signup_ts > visit_ts`, etc.

### 7. Cohort retention
```sql
WITH f AS (SELECT user_id, MIN(<month_start(event_ts)>) AS cohort_month FROM events GROUP BY user_id),
a AS (SELECT DISTINCT user_id, <month_start(event_ts)> AS active_month FROM events)
SELECT f.cohort_month,
       <months_between(f.cohort_month, a.active_month)> AS months_since,
       COUNT(DISTINCT a.user_id) AS users
FROM f JOIN a ON a.user_id = f.user_id
GROUP BY f.cohort_month, 2;
```
Divide `users` by the `months_since = 0` count of the same cohort for retention %.

### 8. Pivot via conditional aggregation (portable everywhere)
```sql
SELECT region,
       SUM(CASE WHEN category = 'A' THEN amount ELSE 0 END) AS cat_a,
       SUM(CASE WHEN category = 'B' THEN amount ELSE 0 END) AS cat_b
FROM orders GROUP BY region;
```
Prefer this over vendor `PIVOT`: same result, works on every engine.

### 9. Relational division ("bought ALL")
```sql
SELECT customer_id
FROM orders
WHERE product_id IN (10, 20, 30)
GROUP BY customer_id
HAVING COUNT(DISTINCT product_id) = 3;       -- 3 = size of the required set
```

### 10. Anti-join ("never did")
```sql
SELECT c.customer_id
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```
Prefer `NOT EXISTS` over `NOT IN`: `NOT IN` returns nothing if the subquery contains a single NULL.

### 11. Hierarchy (recursive CTE)
```sql
WITH RECURSIVE tree AS (          -- SQL Server / Oracle: omit the word RECURSIVE
  SELECT emp_id, manager_id, name, 0 AS depth FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.emp_id, e.manager_id, e.name, t.depth + 1
  FROM employees e JOIN tree t ON e.manager_id = t.emp_id
)
SELECT * FROM tree;
```
Anchor = roots, recursive part = children of what you already have. Guard against cycles with a depth limit.

### 12. As-of join (history / SCD2)
```sql
SELECT o.order_id, p.price
FROM orders o
JOIN price_history p
  ON p.product_id = o.product_id
 AND o.order_date >= p.valid_from
 AND o.order_date <  p.valid_to;       -- half-open range prevents double matches
```

### 13. Distribution: median, percentiles, buckets
`NTILE(4) OVER (ORDER BY spend)` gives quartiles; `PERCENT_RANK()` gives relative standing; use the dialect's `PERCENTILE_CONT` for medians (section 3). Portable median: `AVG(x)` over the rows where `rn IN ((cnt+1)/2, (cnt+2)/2)` using `ROW_NUMBER()` and `COUNT(*) OVER ()`.

### 14. Pareto / ABC
```sql
WITH p AS (SELECT product_id, SUM(amount) AS rev FROM orders GROUP BY product_id),
c AS (
  SELECT product_id, rev,
         SUM(rev) OVER (ORDER BY rev DESC ROWS UNBOUNDED PRECEDING) * 1.0 / SUM(rev) OVER () AS cum_share
  FROM p
)
SELECT *, CASE WHEN cum_share <= 0.8 THEN 'A' WHEN cum_share <= 0.95 THEN 'B' ELSE 'C' END AS abc
FROM c;
```

### 15. Concurrency / overlap (peak users, rooms needed)
Turn each interval into two events, +1 at start and -1 at end, then take a running sum; its maximum is the peak.
```sql
WITH e AS (
  SELECT start_ts AS ts, 1 AS delta FROM bookings
  UNION ALL
  SELECT end_ts, -1 FROM bookings
), r AS (
  SELECT ts, SUM(delta) OVER (ORDER BY ts, delta ROWS UNBOUNDED PRECEDING) AS concurrent FROM e
)
SELECT MAX(concurrent) FROM r;     -- ORDER BY ts, delta puts -1 (ends) before +1 (starts) at the same instant
```
To merge overlapping intervals into islands, see pattern I in [Gaps and Islands](<Gaps_and_Islands.md>).

### 16. Basket analysis (pairs)
```sql
SELECT a.product_id AS p1, b.product_id AS p2, COUNT(*) AS together
FROM order_items a JOIN order_items b
  ON a.order_id = b.order_id AND a.product_id < b.product_id     -- < drops self-pairs and mirror duplicates
GROUP BY a.product_id, b.product_id ORDER BY together DESC;
```

### 17. Reconciliation
```sql
SELECT COALESCE(a.id, b.id) AS id, a.amount AS system_a, b.amount AS system_b
FROM a FULL OUTER JOIN b ON a.id = b.id
WHERE a.id IS NULL OR b.id IS NULL OR a.amount <> b.amount;
```
(MySQL has no `FULL OUTER JOIN`: `LEFT JOIN ... UNION ... RIGHT JOIN`.)

### 18. Calendar spine (zero-fill)
```sql
SELECT c.day_date, COALESCE(SUM(o.amount), 0) AS revenue
FROM dim_date c LEFT JOIN orders o ON o.order_date = c.day_date
WHERE c.day_date BETWEEN '2026-01-01' AND '2026-01-31'
GROUP BY c.day_date;
```
Filter the *calendar* in `WHERE`, but filter the *fact* table inside the `ON` clause, or the outer join silently turns into an inner join.

---

## 5. Edge-case checklist (copy under every query)

- [ ] Grain stated in one sentence?
- [ ] Duplicates removed *before* `ROW_NUMBER` / `LAG`?
- [ ] First row handled (`LAG` returns NULL)?
- [ ] Ties handled (`ROW_NUMBER` vs `RANK` vs `DENSE_RANK`, plus a tiebreaker in `ORDER BY`)?
- [ ] `ROWS` frame written explicitly on running aggregates?
- [ ] Join fan-out checked (row count before vs after)?
- [ ] Outer join filters in `ON`, not `WHERE`?
- [ ] Division guarded with `NULLIF`; `NOT IN` replaced by `NOT EXISTS`?
- [ ] Missing periods considered (calendar spine) before `LAG` or moving averages?
- [ ] Time zone and date-vs-timestamp boundaries (`>= start AND < end_next_day`)?

## 6. Interview kit

**30-second answer:** "I first state the grain, then map the wording to a pattern: continuity -> islands and gaps, 'per group' -> ranking windows, 'vs previous' -> `LAG`, 'every / never' -> `HAVING COUNT` or `NOT EXISTS`. I build it in CTE layers and check ties, NULLs and fan-out."

**Practice order (highest interview yield first):** 2 Top-N -> 5 Dedup -> 4 Period-over-period -> 1 Islands -> 3 Running totals -> 6 Funnel -> 7 Retention -> 10 Anti-join -> 11 Recursion -> 12 As-of join.
