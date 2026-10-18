---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/powerbi/01_Requirements_Configure_a_Power_BI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/powerbi"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Power BI task for jobs - Requirements + Configure a Power BI task

[← overview](<_index.md>) · [Configure credentials with a REST API →](<02_Configure_credentials_with_a_REST.md>) · section 1/2 of [Power BI task for jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Configure a Power BI task in a Lakeflow Job to orchestrate Power BI semantic model refreshes automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/powerbi](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/powerbi); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- You must follow the same requirements as when publishing to Power BI manually. For details, see [Publish to Power BI Online from Databricks](<../../24_Technology_partners/service/01_Requirements.md#requirements>).
- Have, or create, a Power BI connection. See [Create a Power BI connection in Unity Catalog for orchestration](<../../24_Technology_partners/uc_connect.md>).
- You must have the `USE CONNECTION` privilege in Unity Catalog for that connection, as well as privileges for accessing the tables and SQL warehouse to be used. See [Manage identities, permissions, and privileges for Lakeflow Jobs](<../privileges_e21d18/_index.md>).

After you have a Power BI connection configured, you can create a task to automate publishing using that connection.

Note

The jobs UI displays options dynamically based on other configured settings.

To begin the flow to configure a `Power BI` task:

1. Navigate to the **Tasks** tab in the Jobs UI, for the job to which you want to add a task.
2. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add task**.
3. Enter a **Task name**.
4. In the **Type** drop-down menu, select **Power BI**.
5. Configure the task properties (see the following table for the properties and their use).
6. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<../configure_task/_index.md>).
7. Click **Save task**.

Note

Databricks recommends setting a Azure Databricks service principal to be the **Run as** identity on the task. For the best practices, see [Best practices for jobs governance](<../privileges_e21d18/04_Best_practices_for_jobs_governance.md#best-practices-for-jobs-governance>). The service principal will require the necessary privileges to access the Databricks tables, schemas, Power BI connection, and SQL warehouse used by the task.

When editing a task, the credentials of the current user are used, but when the task is run, the **Run as** identity is used. The identity must have the correct privileges to run the task.

| Power BI task property | Description |
| --- | --- |
| **SQL Warehouse** | The SQL warehouse that processes refreshes in **Import** mode, or queries in **DirectQuery** mode for the semantic model. The Power BI task requires a SQL warehouse. General-purpose compute is not supported. |
| **Power BI connection** | The Power BI connection for this task. The task uses this connection to fetch Power BI workspaces and semantic models, and to publish to Power BI. See [Create a Power BI connection in Unity Catalog for orchestration](<../../24_Technology_partners/uc_connect.md>). |
| **Power BI workspace** | The Power BI workspace to which a semantic model is published. |
| **Power BI semantic model** | The Power BI semantic model to publish. Select an existing model, or type a new model name and click **Publish new semantic model <name>**. |
| **Overwrite existing model** | By default, metadata updates are only appended to an existing model. Checking this box ensures all metadata and data updates propagate to Power BI semantic models when the task is run. |
| **Power BI query mode** | The default query mode for the tables being published. When **DirectQuery** is selected, you can also set query modes on individual tables using the **Configure table query modes** property. One of the following values:   - **Import** The data for the model is cached in Power BI. To update the data, users must refresh the model before using it, which queries the SQL warehouse and loads the data. - **DirectQuery** The data is not stored in Power BI. When the user creates or loads a dashboard, the SQL warehouse is queried for the most recent data.   Power BI query mode is also referred to as storage mode in Power BI. For more information about query modes, see [Semantic model modes in the Power BI service](https://learn.microsoft.com/en-us/power-bi/connect-data/service-dataset-modes-understand). |
| **Tables to update** | The source tables and schemas for the semantic model. If you select a schema for this property, then when you run the task, all tables under the schema at that time are used for the update. The task updates any new tables, columns, comments, and primary key/foreign key relationships. |
| **Authentication method** | Defines how the semantic model authenticates back to the chosen SQL warehouse. When using OAuth, credentials may need to be configured on Power BI after the first task run. If you can't set service principal credentials in the Power BI UI for your configuration, see [Configure credentials with a REST API](#rest-api-credentials). When using PAT, it generates and embeds a PAT for the **Run as** identity. |
| **Configure table query modes** | When **DirectQuery** is selected as the **Power BI query mode**, you can optionally set individual tables to use **Dual** storage mode. Tables set to **Dual** storage mode can act as either **Import** or **DirectQuery** modes depending on the context of the query. For more information, see [Semantic model modes in the Power BI service](https://learn.microsoft.com/en-us/power-bi/connect-data/service-dataset-modes-understand). |
| **Refresh after update** | This option is available if **Import** is selected as the query mode. By default, only the model metadata is updated, but if this checkbox is checked, then it also triggers a data refresh (which queries the SQL warehouse). This refresh can be seen in the refresh history on Power BI. |

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<../configure_task/_index.md>).
