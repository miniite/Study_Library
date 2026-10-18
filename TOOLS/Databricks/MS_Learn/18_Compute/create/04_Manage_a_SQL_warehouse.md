---
id: "TOOLS/Databricks/MS_Learn/18_Compute/create/04_Manage_a_SQL_warehouse"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a SQL warehouse - Manage a SQL warehouse

[← Set a user-level default warehouse](<03_Set_a_user_level_default_warehouse.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create a SQL warehouse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about SQL warehouse requirements, how to configure and manage SQL warehouses using the Azure Databricks UI, and advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace admins and users with CAN MANAGE privileges on a SQL warehouse can complete the following tasks on an existing SQL warehouse:

- To stop a running warehouse, click the stop icon next to the warehouse.
- To start a stopped warehouse, click the start icon next to the warehouse.
- To edit a warehouse, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) then click **Edit**.
- To add and edit permissions, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) then click **Permissions**.

  - Assign **Can view** to allow users to view SQL warehouses, including query history and query profiles. These users cannot run queries on the warehouse.
  - Assign **Can use** to users who need to run queries on the warehouse.
  - Assign **Can monitor** to power users for troubleshooting and optimizing query performance. **Can monitor** permission allows users to run queries and monitor SQL warehouses, including query history and query profiles.
  - Assign **Can manage** to users responsible for SQL warehouse sizing and spend limits decisions.
  - **Is owner** automatically applies to the SQL warehouse's creator.

  To learn about permission levels, see [SQL warehouse ACLs](<../../26_Security_compliance/access_control/_index.md>).
- To upgrade a SQL warehouse to serverless, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), then click **Upgrade to Serverless**.
- To delete a warehouse, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), then click **Delete**.

Note

Contact your Databricks representative to restore deleted warehouses within 14 days.
