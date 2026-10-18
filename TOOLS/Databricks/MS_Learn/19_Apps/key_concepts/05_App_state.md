---
id: "TOOLS/Databricks/MS_Learn/19_Apps/key_concepts/05_App_state"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Key concepts in Databricks Apps - App state

[← App resources](<04_App_resources.md>) · [App authorization →](<06_App_authorization.md>) · section 5/6 of [Key concepts in Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about key concepts in Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

App state includes any data or context that the app needs to persist across user sessions or interactions. Apps don't preserve in-memory state after restarts. Any data held in memory is lost when the app shuts down.

You can store state in the following ways:

- In-memory storage for temporary data within a single session. This data is lost when the app restarts.
- Local file system for temporary files during app execution. This data is lost when the app restarts.
- Azure Databricks tables using [Databricks SQL](<../../09_Data_warehousing/get_started.md>) for persistent structured data and analytics workloads.
- [Workspace files](<../../06_Data_guides/workspace.md>) for persistent unstructured data.
- [Unity Catalog volumes](<../../06_Data_guides/volumes/_index.md>) for persistent unstructured data with Unity Catalog governance.

- [Lakebase database instances](<../../08_Lakebase_Postgres/instances.md>) for persistent relational data with PostgreSQL compatibility.

Common use cases include caching query results, saving user preferences, or logging user actions across sessions.
