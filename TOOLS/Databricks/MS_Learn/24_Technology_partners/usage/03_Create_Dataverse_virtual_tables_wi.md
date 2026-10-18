---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/usage/03_Create_Dataverse_virtual_tables_wi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Databricks data on Microsoft Power Platform - Create Dataverse virtual tables with your Azure Databricks data

[← Use your Azure Databricks data to build Power Automate flows](<02_Use_your_Azure_Databricks_data_to.md>) · [Conduct batch updates →](<04_Conduct_batch_updates.md>) · section 3/5 of [Use Azure Databricks data on Microsoft Power Platform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to build apps in Power Apps and flows in Power Automate using Databricks data on Microsoft Power Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can also create Dataverse virtual tables with the Azure Databricks connector. Virtual tables, also known as virtual entities, integrate data from external systems with Microsoft Dataverse. A virtual table defines a table in Dataverse without storing the physical table in the Dataverse database. To learn more about virtual tables, see [Get started with virtual tables (entities)](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/virtual-entities/get-started-ve).

Note

Although virtual tables do not consume Dataverse storage capacity, Databricks recommends using direct connections for better performance.

You must have the System Customizer or System Admin role. For more information, see [security roles for Power Platform](https://learn.microsoft.com/en-us/power-platform/admin/database-security#environments-without-a-dataverse-database).

Follow these steps to create a Dataverse virtual table:

1. In Power Apps, from the sidebar, click **Tables**.
2. Click **+ New Table** from the menu bar and select **Create a virtual table**.
3. Select an existing Azure Databricks connection or create a new connection to Azure Databricks. To add a new connection, see [Create an Azure Databricks connection on Microsoft Power Platform](<../setup.md>).

   - Databricks recommends using a service principal connection to create a virtual table.
4. Click **Next**.
5. Select the tables to represent as a Dataverse virtual table.

   Note

   Dataverse virtual tables require a primary key. The key must either be a GUID (string), bigInt, or an integer. Views cannot be virtual tables, but materialized views can be.
6. Click **Next**.
7. Configure the virtual table by updating the details of the table, if necessary.
8. Click **Next**.
9. Confirm the details of the data source and click **Finish**.
10. Use the Dataverse virtual table in Power Apps, Power Automate, and Copilot Studio.

For a list of known limitations of Dataverse virtual tables, see [Known limitations and troubleshooting](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/limits-tshoot-virtual-tables).

### Should you use virtual tables or a direct connection?

Dataverse virtual tables and a direct connection offer different advantages. The method you choose depends on your use case. The table below summarizes the main capabilities of each method.

| Data access method | End-user credential passthrough via OAuth | Zero-copy | Read | Write to Azure Databricks | Canvas Apps | Model driven apps |
| --- | --- | --- | --- | --- | --- | --- |
| Direct connection | ✔ | ✔ | ✔ | ✔ | ✔ |  |
| Dataverse virtual tables |  | ✔ | ✔ | ✔ | ✔ | ✔ |
