---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/extensions/02_Update_an_extension_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/extensions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Postgres extensions - Update an extension version

[← Query available extensions + Install an extension](<01_Query_available_extensions_Install.md>) · [overview ↑](<_index.md>) · section 2/2 of [Postgres extensions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Postgres extensions supported by Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/extensions](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/extensions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase updates supported extensions to newer versions over time. When an extension is updated, existing installations keep their current version until you update them. New versions are announced in the [Lakebase release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/lakebase/).

To check the extension versions currently installed in your database, run:

```sql
SELECT * FROM pg_extension;
```

To update an installed extension to the latest available version, run:

```sql
ALTER EXTENSION <extension_name> UPDATE;
```

To update to a specific version, use `UPDATE TO`:

```sql
ALTER EXTENSION postgis UPDATE TO '3.5.7';
```

Note

When Lakebase makes a new extension version available, the compute must restart before you can install or update to that version. A restart can happen on its own through [scale to zero](<../scale_to_zero.md>) or when Lakebase applies a [compute update](<../updates.md>), such as a Postgres upgrade or security patch. If your compute never restarts, because scale to zero is disabled or the compute is constantly active, [restart it manually](<../manage_computes/_index.md>) to make the new version available. Restarting a compute briefly interrupts active connections.
