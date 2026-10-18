---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/backup_methods"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/backup-methods"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Backup and restore methods

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/backup-methods)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about different backup and restore methods
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/backup-methods](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/backup-methods); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase supports different backup and restore options, which you can use separately or in combination, depending on your requirements.

| Method | Description |
| --- | --- |
| [Point-in-time restore](<point_in_time_restore.md>) | Create a new branch from any point in time for recovery from data loss or unintended changes. |
| [Snapshots](<snapshots/_index.md>) | Create and restore from snapshots for regular backups or before schema changes. |
| [Postgres pg\_dump & pg\_restore](<pg_dump_restore.md>) | Create and restore database backups using native Postgres tools for disaster recovery. |
