---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_sql_lookup_tutorial/05_Step_4_Create_and_configure_the_jo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a control table to drive a For each job - Step 4: Create and configure the job

[← Step 3: Create the lookup query](<04_Step_3_Create_the_lookup_query.md>) · [Extend the pattern →](<06_Extend_the_pattern.md>) · section 5/6 of [Use a control table to drive a For each job](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Scale data ingestion across hundreds of sources using a metadata-driven control table with SQL and For each tasks in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With both queries saved, create the job and add its two tasks: the SQL lookup task that reads the control table, and the `For each` task that runs the analysis for each row.

### Create the job

In your Azure Databricks workspace, in the sidebar click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** > ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Job**. Give the job a descriptive name, such as `Segment Analysis`.

### Configure the SQL lookup task

This task reads the control table and makes its rows available to the `For each` task by running the `read_segments` query you saved in Step 3.

1. Click the **SQL query** tile to configure the first task. If the **SQL query** tile is not available, click **Add another task type** and search for **SQL query**.
2. Set **Task name** to `read_segments`.
3. If necessary, select **SQL query** from the **Type** drop-down menu.
4. In the **SQL query** field, select the `read_segments` query you saved in Step 3.
5. Set **SQL warehouse** to a warehouse in your workspace.
6. Click **Create task**.

When this task runs, Azure Databricks captures the result as a JSON array in `tasks.read_segments.output.rows`. SQL task output is always returned as a JSON array, so you do not need any extra configuration. The general form of the reference is `tasks.<task-name>.output.rows`, where `<task-name>` matches the task name you set. The output looks like this:

```json
[
  { "property_type": "Urban Year-Round", "min_price": 150 },
  { "property_type": "Summer Getaway", "min_price": 200 },
  { "property_type": "Ski Resort", "min_price": 250 }
]
```

### Configure the `For each` task

The `For each` task reads the SQL output and launches one nested task run per row.

1. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add task** and select **For each**.
2. Set **Task name** to `process_segments`.
3. Verify that **Depends on** is set to `read_segments`.
4. In the **Inputs** field, enter the row array captured by the SQL task:

   ```
   {{tasks.read_segments.output.rows}}
   ```
5. Set **Concurrency** to `2` to run two iterations in parallel. Increase this value when your nested task supports higher parallelism.
6. To complete this task, click **Add a task to loop over** and configure the nested task that runs on each iteration.

The `For each` task and its nested task are created together as a single task. Configure the nested task based on the type you chose in Step 2:

#### Notebook task

1. Set **Task name** to `run_segment_analysis`.
2. Set **Type** to **Notebook**.
3. Set **Path** to the notebook you created in Step 2.
4. Click **Parameters**, then click **Add** to add each parameter:

   - **Key**: `property_type`, **Value**: `{{input.property_type}}`
   - **Key**: `min_price`, **Value**: `{{input.min_price}}`

   Each `{{input.<key>}}` reference resolves to the matching field from the current iteration's row.
5. Click **Create task** to create the `For each` task and its nested task together.

#### SQL task

This task runs the `run_segment_analysis` query you saved in Step 2.

1. Set **Task name** to `run_segment_analysis`.
2. Set **Type** to **SQL**, then set **SQL task** to **Query**.
3. In the **SQL query** field, select the `run_segment_analysis` query you saved in Step 2.
4. Set **SQL warehouse** to a warehouse in your workspace.
5. Click **Parameters**, then click **Add** to add each parameter:

   - **Key**: `property_type`, **Value**: `{{input.property_type}}`
   - **Key**: `min_price`, **Value**: `{{input.min_price}}`

   Each `{{input.<key>}}` reference resolves to the matching field from the current iteration's row.
6. Click **Create task** to create the `For each` task and its nested task together.

Your job Directed Acyclic Graph (DAG) now shows `read_segments` flowing into `process_segments`, with the nested task inside the `For each` node.

## Step 5: Run the job and verify

1. Click **Run now** to trigger the job.
2. Select the **Runs** tab to see the run. The first run of a job takes a few minutes to start compute; when it completes, it appears in the list.
3. Click the `process_segments` node to expand the `For each` task.
4. The run page shows a table of iterations, one row per segment, each with its status, start time, and duration.
5. Click any iteration row to open its output and confirm it analyzed the expected segment.

You can see the results of each iteration independently. If a specific iteration fails, you can rerun only that iteration from the job run page without rerunning the whole job.
