---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/create_recurring_job/03_Step_3_Run_a_backfill_for_older_da"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a recurring query with backfill support using Lakeflow Jobs - Step 3: Run a backfill for older data

[← Step 2: Create a job to schedule the query](<02_Step_2_Create_a_job_to_schedule_th.md>) · [overview ↑](<_index.md>) · section 3/3 of [Set up a recurring query with backfill support using Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Set up a recurring, parameterized query with backfill support in Lakeflow Jobs by scheduling a SQL query that processes a daily time range.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can run a backfill to fill in older data. For example, if you want the last week's data populated in your table. The following instructions creates 7 backfill runs to process each of the last 7 days data.

1. Click the down arrow (![Chevron down icon.](<../../_media/chevrondownicon_7c099a_26a893.svg>)) next to **Run now** at the top of the page.
2. Select **Run backfill** from the drop down that appears. This opens the **Run backfill** dialog.
3. Change the date range to the range that you want to backfill. Choose the **Start** as 7 days prior, at 12:00 AM, and the **End** as today, also at 12:00 AM. For example, you might choose `09/14/2025, 12:00 AM` as your start time and `09/21/2025, 12:00 AM` as your end time.
4. Select **Every** `1` `Day` for the time interval of each backfill.
5. Under **Job parameters**, your existing parameters are shown with keys and values. Confirm that the `data_interval_end` parameter is set to `{{backfill.iso_datetime}}` and `lookback_days` is `1`.
6. Click **Run** to start the backfill runs. This triggers 7 runs for backfilling, one for each day.

Backfills can run in parallel or sequentially, depending on your job setup. For more details about backfills, see [Backfill jobs](<../backfill_jobs.md>).
