---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/schedule_refreshes/03_Timeouts_for_refreshes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule refreshes - Timeouts for refreshes

[← Track the status of a refresh](<02_Track_the_status_of_a_refresh.md>) · [Get notifications for scheduled refreshes →](<04_Get_notifications_for_scheduled_re.md>) · section 3/5 of [Schedule refreshes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Schedule refreshes for standalone materialized views and streaming tables by time, on upstream updates with `TRIGGER ON UPDATE`, or through a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipeline refreshes are run with a timeout that limits how long they can run. For standalone pipelines created or updated on or after August 14, 2025, the timeout is captured when you update by running `CREATE OR REFRESH`:

- If a `STATEMENT_TIMEOUT` is set, that value is used. See [STATEMENT\_TIMEOUT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/parameters/statement_timeout).
- Otherwise, the timeout from the SQL warehouse used to run the command is used. See [Statement timeout](<../../18_Compute/warehouse_behavior.md#statement-timeout>).
- If the warehouse does not have a timeout configured, a default of 2 days applies.

The timeout is used on the initial create, but also on scheduled refreshes that follow.

For streaming tables that were last updated prior to August 14, 2025, the timeout is set to 2 days.

**Example: Set a timeout for a refresh**
You can explicitly control how long a refresh is allowed to run by setting a statement-level timeout when creating or updating the dataset:

```sql
SET STATEMENT_TIMEOUT = 21600;

CREATE OR REFRESH MATERIALIZED VIEW my_catalog.my_schema.my_mv
  SCHEDULE EVERY 12 HOURS
AS SELECT * FROM large_source_table;
```

This sets up the materialized view to be refreshed every 12 hours, and if a refresh takes more than 6 hours, it times out and waits for the next scheduled refresh.

### How scheduled refreshes handle timeouts

Timeouts are synchronized only when you explicitly run `CREATE OR REFRESH`.

- Scheduled refreshes continue using the timeout captured during the most recent `CREATE OR REFRESH`.
- Changing the warehouse timeout alone does not affect existing scheduled refreshes.

Important

After changing a warehouse timeout, run `CREATE OR REFRESH` again to apply the new timeout to future scheduled refreshes.
