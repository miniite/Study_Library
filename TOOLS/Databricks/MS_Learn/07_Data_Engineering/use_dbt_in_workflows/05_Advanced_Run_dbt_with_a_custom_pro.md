---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_dbt_in_workflows/05_Advanced_Run_dbt_with_a_custom_pro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dbt transformations in Lakeflow Jobs - (Advanced) Run dbt with a custom profile

[← Access dbt task output and artifacts](<04_Access_dbt_task_output_and_artifac.md>) · [(Advanced) Use dbt Python models in a workflow →](<06_Advanced_Use_dbt_Python_models_in.md>) · section 5/6 of [Use dbt transformations in Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Run dbt Core transformations as a task in a Lakeflow Job to automate, schedule, monitor, and archive your dbt project alongside other workflow tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To run your dbt task with a SQL warehouse (recommended) or all-purpose compute, use a custom `profiles.yml` defining the warehouse or Azure Databricks compute to connect to. To create a job that runs the jaffle shop project with a warehouse or all-purpose compute, perform the following steps.

Note

Only a SQL warehouse or all-purpose compute can be used as the target for a dbt task. You cannot use job compute as a target for dbt.

1. Create a fork of the [jaffle\_shop](https://github.com/dbt-labs/jaffle_shop) repository.
2. Clone the forked repository to your desktop. For example, you could run a command like the following:

   ```bash
   git clone https://github.com/<username>/jaffle_shop.git
   ```

   Replace `<username>` with your GitHub handle.
3. Create a new file called `profiles.yml` in the `jaffle_shop` directory with the following content:

   ```yaml
   jaffle_shop:
     target: databricks_job
     outputs:
       databricks_job:
         type: databricks
         method: http
         schema: '<schema>'
         host: '<http-host>'
         http_path: '<http-path>'
         token: "{{ env_var('DBT_ACCESS_TOKEN') }}"
   ```

   - Replace `<schema>` with a schema name for the project tables.
   - To run your dbt task with a SQL warehouse, replace `<http-host>` with the **Server Hostname** value from the [Connection Details](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your SQL warehouse. To run your dbt task with all-purpose compute, replace `<http-host>` with the **Server Hostname** value from the [Advanced Options, JDBC/ODBC](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your Azure Databricks compute.
   - To run your dbt task with a SQL warehouse, replace `<http-path>` with the **HTTP Path** value from the [Connection Details](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your SQL warehouse. To run your dbt task with all-purpose compute, replace `<http-path>` with the **HTTP Path** value from the [Advanced Options, JDBC/ODBC](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your Azure Databricks compute.

   You do not specify secrets, such as access tokens, in the file because you check this file into source control. Instead, this file uses the dbt templating functionality to insert credentials dynamically at runtime. For more information about accessing environment variables in dbt, see [Environment variables](https://docs.getdbt.com/docs/build/environment-variables) in the dbt documentation.

   Note

   The generated credentials are valid for the duration of the run, up to a maximum of 30 days, and are automatically revoked after completion.
4. Check this file into Git and push it to your forked repository. For example, you could run commands like the following:

   ```bash
   git add profiles.yml
   git commit -m "adding profiles.yml for my Databricks job"
   git push
   ```
5. Click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar of the Databricks UI.
6. Select the dbt job and click the **Tasks** tab.
7. In **Source**, click **Edit** and enter your forked jaffle shop GitHub repository details.

   ![Configure forked project repo](<../../_media/dbt_task_configure_repo_a12b77_0ae3b6.png>)
8. In **SQL warehouse**, select **None (Manual)**.

   Note

   If you set a **Catalog** or **Schema** in the standard task configuration, clear both before switching the **SQL warehouse** to **None (Manual)**. A catalog or schema can only be set when a SQL warehouse is selected, so leaving either set causes the task to fail validation with the error `Catalog can only be defined if the warehouseId is defined.`
9. In **Profiles Directory**, enter the relative path to the directory containing the `profiles.yml` file. Leave the path value blank to use the default of the repository root.
