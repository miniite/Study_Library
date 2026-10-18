---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/extensions/01_Query_available_extensions_Install"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/extensions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Postgres extensions - Query available extensions + Install an extension

[← overview](<_index.md>) · [Update an extension version →](<02_Update_an_extension_version.md>) · section 1/2 of [Postgres extensions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Postgres extensions supported by Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/extensions](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/extensions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Query available extensions

To see all extensions available in your database, including those in the table above, run:

```sql
SELECT * FROM pg_available_extensions ORDER BY name;
```

Note

Extensions that appear in the results but not in the table above are installed for system use.

## Check installed extensions

To view the extensions currently installed in your database and their versions, run:

```sql
SELECT * FROM pg_extension;
```

Unless otherwise noted, supported extensions can be installed using [CREATE EXTENSION](https://www.postgresql.org/docs/16/sql-createextension.html) syntax.

```sql
CREATE EXTENSION <extension_name>;
```

### Install extensions with dependencies

Some extensions depend on other extensions. Use `CASCADE` to automatically install required dependencies. For example, PostGIS-related extensions require the base `postgis` extension:

```sql
CREATE EXTENSION postgis_topology CASCADE;
```

This installs `postgis_topology` and automatically installs `postgis` if it's not already installed.

### Install extensions safely

Use `IF NOT EXISTS` to avoid errors if the extension is already installed:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

You can combine both options:

```sql
CREATE EXTENSION IF NOT EXISTS postgis_raster CASCADE;
```

### Installation locations

You can install extensions from the Lakebase SQL Editor or from a client such as `psql` that permits running SQL queries. For information about using the Lakebase SQL Editor, see [Query with Lakebase SQL Editor](<../sql_editor.md>). For information about connecting with Postgres clients, see [Connect to your project](<../connect.md>).
