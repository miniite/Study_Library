---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/usage/02_Use_your_Azure_Databricks_data_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Databricks data on Microsoft Power Platform - Use your Azure Databricks data to build Power Automate flows

[← Prerequisites + Use your Azure Databricks data to build Power canvas apps](<01_Prerequisites_Use_your_Azure_Datab.md>) · [Create Dataverse virtual tables with your Azure Databricks data →](<03_Create_Dataverse_virtual_tables_wi.md>) · section 2/5 of [Use Azure Databricks data on Microsoft Power Platform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to build apps in Power Apps and flows in Power Automate using Databricks data on Microsoft Power Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Databricks [Statement Execution API](https://docs.databricks.com/api/statement-execution/v1/statement-execution) and [Jobs API](https://docs.databricks.com/api/workspace/jobs) are exposed within Power Automate, allowing you to write SQL statements and run existing Jobs. To create a Power Automate flow using Azure Databricks as an action, do the following:

1. From the leftmost navigation bar in Power Automate, click **Create**.
2. Create a flow and add any trigger type.
3. From your new flow, click **+** and search for "Databricks" to see the available actions.
4. To write a SQL query, select one of the following actions:

   - **Execute a SQL Statement**: Write and run a SQL statement. Enter the following:

     - For **Body/warehouse\_id**, enter the ID of the warehouse upon which to execute the SQL statement.
     - For **Body/statement\_id**, enter the ID of the SQL statement to execute.

     For more about advanced parameters, see [the API documentation](https://docs.databricks.com/api/workspace/statementexecution/executestatement).
   - **Check status and get results**: Check the status of a SQL statement and gather results. Enter the following:

     - For **Statement ID**, enter the ID returned when the SQL statement was executed.

     For more about the parameter, see [the API documentation](https://docs.databricks.com/api/workspace/statementexecution/getstatement).
   - **Cancel the execution of a statement:** Terminate execution of a SQL statement. Enter the following:

     - For **Statement ID**, enter the ID of the SQL statement to terminate.

     For more about the parameter, see [the API documentation](https://docs.databricks.com/api/workspace/statementexecution/cancelexecution).
   - **Get result by chunk index:** Get results by chunk index, which is suitable for large result sets. Enter the following:

     - For **Statement ID**, enter the ID of the SQL statement whose results you want to retrieve.
     - For **Chunk index**, enter the target chunk index.

     For more about the parameters, see [the API documentation](https://docs.databricks.com/api/workspace/statementexecution/getstatementresultchunkn).
5. To interact with an existing Azure Databricks Job, select one of the following actions:

   - **List jobs:** Retrieves a list of jobs. For more information, see [the API documentation](https://docs.databricks.com/api/workspace/jobs/list).
   - **Trigger a new job run:** Runs a job and returns the `run_id` of the triggered run. For more information, see [the API documentation](https://docs.databricks.com/api/workspace/jobs/runnow).
   - **Get a single job run:** Returns metadata about a run, including run status (e.g., `RUNNING`, `SUCCESS`, `FAILED`), start and end time, run durations, cluster information, and so on. For more information, see [the API documentation](https://docs.databricks.com/api/workspace/jobs/getrun).
   - **Cancel a run:** Cancels a job run or a task run. For more information, see [the API documentation](https://docs.databricks.com/api/workspace/jobs/cancelrun).
   - **Get the output for a single run:** Retrieves the output and metadata of a single job or task run. For more information, see [the API documentation](https://docs.databricks.com/api/workspace/jobs/getrunoutput).
