---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/introduction/04_Data_warehousing_analytics_and_BI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/introduction/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks? - Data warehousing, analytics, and BI

[← Machine learning, AI, and data science](<03_Machine_learning_AI_and_data_scien.md>) · [Data governance and secure data sharing →](<05_Data_governance_and_secure_data_sh.md>) · section 4/6 of [What is Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn what the Azure Databricks Data + AI Platform is.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/introduction/](https://learn.microsoft.com/en-us/azure/databricks/introduction/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks combines user-friendly UIs with cost-effective compute resources and infinitely scalable, affordable storage to provide a powerful platform for running analytic queries. Administrators configure scalable compute clusters as [SQL warehouses](<../../18_Compute/sql_warehouse.md>), so end users can run queries without managing the complexities of working in the cloud. SQL users can query data in the lakehouse using the [SQL query editor](<../../09_Data_warehousing/sql_editor.md>) or in notebooks. [Notebooks](<../../20_Notebooks/notebooks.md>) support Python, R, and Scala in addition to SQL, and let users embed [visualizations](<../../06_Data_guides/visualizations.md>) alongside links, images, and commentary written in markdown.

To deliver consistent insights, define a shared semantic layer with [Unity Catalog semantics](<../../27_Unity_Catalog/uc_semantics.md>). You define business KPIs once as [metric views](<../../27_Unity_Catalog/metric_views.md>) and query them across any dimension, giving both people and AI tools a single, governed source for your metrics. On top of this layer, you can build [AI/BI dashboards](<../../16_Business_intelligence/dashboards.md>), which provide AI-assisted authoring, an enhanced visualization library, and a streamlined configuration experience. Business users can also explore data in natural language with [Genie Agents](<../../11_Genie/genie_agents.md>), which use AI tailored to your organization's terminology and data.
