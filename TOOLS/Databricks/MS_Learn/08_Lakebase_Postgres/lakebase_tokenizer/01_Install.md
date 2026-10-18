---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_tokenizer/01_Install"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# lakebase_tokenizer - Install

[← overview](<_index.md>) · [Quick start →](<02_Quick_start.md>) · section 1/4 of [lakebase_tokenizer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Reference for the lakebase\_tokenizer extension: configurable text tokenization for PostgreSQL full-text search in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Install the extension in your database. The examples on this page use a dedicated schema to make the extension objects easy to identify:

```sql
CREATE SCHEMA IF NOT EXISTS tokenizer_ext;
CREATE EXTENSION IF NOT EXISTS lakebase_tokenizer WITH SCHEMA tokenizer_ext;
```

The extension is relocatable. You can replace `tokenizer_ext` with another schema when you install it.

### Upgrade the extension

A new Lakebase Search release can add features, fixes, and performance improvements. PostgreSQL does not automatically update the installed extension version. Check the installed and latest available versions:

```sql
SELECT installed_version, default_version
FROM pg_available_extensions
WHERE name = 'lakebase_tokenizer';
```

Update the extension to the latest available version:

```sql
ALTER EXTENSION lakebase_tokenizer UPDATE;
```

`ALTER EXTENSION` does not regenerate stored `tsvector` values or rebuild dependent GIN or `lakebase_bm25` indexes. If an update changes tokenization output, regenerate stored `tsvector` values and follow the release notes for any required index maintenance.
