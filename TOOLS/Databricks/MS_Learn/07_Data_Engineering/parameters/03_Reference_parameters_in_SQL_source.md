---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/parameters/03_Reference_parameters_in_SQL_source"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use parameters with pipelines - Reference parameters in SQL source code

[← Define pipeline parameters](<02_Define_pipeline_parameters.md>) · [Pipeline parameters in Lakeflow Jobs →](<04_Pipeline_parameters_in_Lakeflow_Jo.md>) · section 3/6 of [Use parameters with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Parameterize Lakeflow pipeline code so a single pipeline can run against different catalogs, schemas, or tables without editing the source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters](https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reference a parameter by prefixing the key with a colon. Azure Databricks binds the value as a string at update time:

```sql
CREATE OR REFRESH MATERIALIZED VIEW transaction_summary AS
SELECT account_id,
  COUNT(txn_id) AS txn_count,
  SUM(txn_amount) AS account_revenue
FROM :source_catalog.sales.transactions
WHERE txn_date >= :start_date
GROUP BY account_id
```

To use a parameter in an identifier position, such as a catalog, schema, or table name, wrap it in `IDENTIFIER()`:

```sql
USE CATALOG IDENTIFIER(:source_catalog);
USE SCHEMA IDENTIFIER(:source_schema);

CREATE OR REFRESH MATERIALIZED VIEW daily_sales AS
SELECT date(timestamp) AS date,
  SUM(price) AS total_sales
FROM transactions
GROUP BY date;
```

If your source code references a parameter that has no value at update time, the update fails with an error. The pipeline ignores extra parameters that the code doesn't reference.

## Override parameters at update time

You can override parameter values for a single update without changing the saved defaults.

- From the pipeline UI, click **Run with different settings** and edit the **Parameters** section.
- From a pipeline task in a job, set parameter overrides in the task's **Parameters** field. See [Parameters](<../pipeline/02_Run_a_pipeline_continuously_with_a.md#parameters>).
- From the API, pass a `parameters` map in the [Start update](https://docs.databricks.com/api/workspace/pipelines/startupdate) request.

Azure Databricks records the parameters for a specific update in the update history and displays them in the **Run parameters** column of the pipeline runs list.

## Parameter precedence

When you define the same key in more than one place, the value with the highest precedence wins. From highest to lowest:

1. **Job run parameters**: values supplied for a single job run (overrides).
2. **Job parameters**: defaults defined on the parent job.
3. **Pipeline task parameters**: values set on the pipeline task.
4. **Pipeline parameters**: defaults defined in pipeline settings.

This matches the precedence used by other [job parameter task types](<../job_parameters.md#pushdown>).
