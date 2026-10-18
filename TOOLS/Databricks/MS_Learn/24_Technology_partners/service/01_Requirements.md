---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/service/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Publish to the Power BI service from Azure Databricks - Requirements

[← overview](<_index.md>) · [Publish Azure Databricks tables to a Power BI semantic model →](<02_Publish_Azure_Databricks_tables_to.md>) · section 1/6 of [Publish to the Power BI service from Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Publish Azure Databricks tables and schemas to Power BI semantic models from the Azure Databricks UI, or manually connect to Azure Databricks as a Power BI data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Your data must be in Unity Catalog, and your compute must be Unity Catalog enabled. Hive metastore is not currently supported.
- You must have a Power BI Premium license (Premium capacity, Premium Per User (PPU), or Microsoft Fabric capacity).
- You must enable **Read Write** for the **XMLA Endpoint** in your Power BI capacity. Follow this [link](https://learn.microsoft.com/en-us/power-bi/enterprise/service-premium-connect-tools#enable-xmla-read-write) for instructions.
- If you are authenticating using machine-to-machine (M2M) OAuth, ensure you have set up a Azure Databricks service principal. See [Configure service principals on Azure Databricks for Power BI](<../m2m.md>).
- If users want to edit semantic models in the Power BI Service after publishing, you must enable **Users can edit data models in Power BI service (preview)** in the workspace settings. You can also edit the Semantic Model using [Tabular Editor](https://tabulareditor.com/) by making a connection using the XMLA endpoint.
- If your Power BI workspace uses a private link, you must update the dataset's datasource credentials manually in Power BI.
- A Databricks SQL warehouse.
