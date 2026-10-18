---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/create_recurring_job/01_Prerequisite_Step_1_Create_a_query"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a recurring query with backfill support using Lakeflow Jobs - Prerequisite + Step 1: Create a query

[← overview](<_index.md>) · [Step 2: Create a job to schedule the query →](<02_Step_2_Create_a_job_to_schedule_th.md>) · section 1/3 of [Set up a recurring query with backfill support using Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Set up a recurring, parameterized query with backfill support in Lakeflow Jobs by scheduling a SQL query that processes a daily time range.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisite

To complete this tutorial, you must have access to the system tables in Azure Databricks.

For this tutorial, you create a query that uses parameters to describe which data to pull. For example, this tutorial uses billing data from the system tables to calculate daily Azure Databricks costs.

The query uses two parameters:

| Parameter | Use |
| --- | --- |
| `data_interval_end` | The date that the job is run (for the recurring schedule), which is the end of the time range that should be processed. Or, for backfill jobs, the end date for which data to backfill. |
| `lookback_days` | How many days worth of data to query. The query looks back from the `data_interval_end`, which is typically the time or date that the query is run, so you want to lookback, rather than forward. |

Follow these steps to create a query:

1. From your workspace, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New**, then ![Notebook icon.](<../../_media/notebookicon_17a6eb_3395a3.svg>) **Notebook** to create a new notebook.
2. The name defaults to `Untitled Notebook <date-time>`. Click the name at the top of the notebook, and give it a descriptive name, such as `Query billing with parameters tutorial`.
3. At the top of the notebook editor, choose **SQL** from the language selector.
4. In the first cell, add the following code. The `catalog` and `schema` variables set where to create the destination table. Change them to a catalog and schema that you have access to. The `INSERT` processes the last `:lookback_days` days of billing data, ending on `:data_interval_end`:

   ```sql
   DECLARE OR REPLACE VARIABLE catalog STRING DEFAULT 'main';
   DECLARE OR REPLACE VARIABLE schema  STRING DEFAULT 'example_output';

   CREATE SCHEMA IF NOT EXISTS IDENTIFIER(catalog || '.' || schema);

   CREATE TABLE IF NOT EXISTS IDENTIFIER(catalog || '.' || schema || '.tutorial_databricks_product_spend') (billing_origin_product STRING, usage_date DATE, total_dollar_cost DECIMAL(12, 2));

   -- Process the last :lookback_days days, ending on :data_interval_end
   INSERT INTO TABLE IDENTIFIER(catalog || '.' || schema || '.tutorial_databricks_product_spend')
     REPLACE WHERE
       usage_date >= date_add(:data_interval_end, - CAST(:lookback_days AS INT)) AND usage_date < :data_interval_end
     SELECT
       usage.billing_origin_product,
       usage.usage_date,
       SUM(usage.usage_quantity * list_prices.pricing.effective_list.default) AS total_dollar_cost
     FROM
       system.billing.usage AS usage
         JOIN system.billing.list_prices AS list_prices
           ON usage.sku_name = list_prices.sku_name
           AND usage.usage_end_time >= list_prices.price_start_time
           AND (
             list_prices.price_end_time IS NULL
             OR usage.usage_end_time < list_prices.price_end_time
           )
     WHERE
       usage.usage_date >=
         date_add(:data_interval_end, -CAST(:lookback_days AS INT))
       AND usage.usage_date <
         :data_interval_end
     GROUP BY
       usage.billing_origin_product,
       usage.usage_date
   ```
5. Add the two parameters by clicking **Edit**, **Add parameter**. The parameters should have the following names and default values:

   | Name | Default value |
   | --- | --- |
   | `lookback_days` | `1` |
   | `data_interval_end` | <*none*>. This parameter is always required. |

   To learn about parameters and how to access them in different task types or from Python, see [Access parameter values from a task](<../parameter_use.md>).

Your query is now ready. The query reads the data for a full day from the system tables, and then replaces the existing data in the destination table using `REPLACE WHERE`. By replacing data instead of inserting the data, the query does no harm if a day is run a second time. In fact, this allows you to re-run a day in case of an error in processing, or late-arriving data.

`REPLACE WHERE` works on any Delta table. The predicate is an arbitrary expression over the table's columns, so the destination table does not need to be partitioned on `usage_date`.

Your `SELECT` must only return rows within the range of the `REPLACE WHERE` predicate, or the write fails with a [DELTA\_REPLACE\_WHERE\_MISMATCH](https://learn.microsoft.com/en-us/azure/databricks/error-messages/error-classes#delta_replace_where_mismatch) error. See [`REPLACE WHERE`](<../selective_overwrite/01_REPLACE_WHERE.md#replace-where>).

You can test the query by following these steps:

1. Provide a value for `data_interval_end` above the cells of the notebook, in the form `yyyy-mm-dd`, for example, `2025-10-02`.
2. Optionally, click ![Circle icon.](<../../_media/circleicon_801c6a_4e79ae.svg>) **Connect** and choose a compute resource to use.
3. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run all**.
4. After the run completes, you can view the table that was created by opening the ![Catalog icon.](<../../_media/catalogicon_3ab614_b99929.svg>) **Catalog** from the left menu, then choosing your catalog and schema that you set in the query.

Next, create a recurring schedule for the query.
