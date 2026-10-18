---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/guides/05_Productionize_workloads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/guides/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data guides - Productionize workloads

[← Configure workspaces and infrastructure](<04_Configure_workspaces_and_infrastru.md>) · [overview ↑](<_index.md>) · section 5/5 of [Data guides](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to find, access, and work with data on the Databricks Data + AI Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/guides/](https://learn.microsoft.com/en-us/azure/databricks/guides/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All Azure Databricks products are built to accelerate the path from development to production, and for scale and stability. This section provides a brief introduction to the suite of tools recommended for getting workloads into production.

| Feature area | Resources |
| --- | --- |
| ETL pipelines | Lakeflow pipelines provide a declarative syntax for building and productionizing ETL pipelines. See [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>). |
| Orchestration | Jobs allows you to define complex workflows with dependencies, triggers, and schedules. See [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>). |
| CI/CD | Declarative Automation Bundles make it easy to manage and deploy data, assets, and artifacts across workspaces. See [What are Declarative Automation Bundles?](<../../23_Developers/bundles_ac2b9f.md>). |
