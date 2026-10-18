---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/projects_f51e42"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/projects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Projects

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/projects)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Lakebase organizes database resources into projects, branches, computes, and databases.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/projects](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/projects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase resources are organized into a **project** structure. A project is the top-level container for your database resources. The project holds your branches, computes, roles, and databases. Think of a project as the unit of organization for one application or workload.

```
Databricks Workspace
  └── Project(s)
      └── Branch(es)
          ├── Compute (primary R/W)
          ├── Read replica(s) (optional)
          ├── Role(s)
          └── Database(s)
                 └── Schema(s)
```

| Object | Description |
| --- | --- |
| **Project** | The top-level container for your database resources. A project contains branches, databases, roles, and compute resources. See [Manage projects](<manage_projects.md>). |
| **Branch** | An isolated database environment that shares storage with its parent branch. Each project can contain multiple branches. See [Manage branches](<manage_branches/_index.md>). |
| **Compute** | The Postgres server that powers a branch. Each branch has its own compute that provides the processing power and memory for database operations. See [Manage computes](<manage_computes/_index.md>). |
| **Database** | A standard Postgres database within a branch. Each branch can contain multiple databases with their own tables, schemas, and data. See [Manage databases](<manage_databases.md>). |
