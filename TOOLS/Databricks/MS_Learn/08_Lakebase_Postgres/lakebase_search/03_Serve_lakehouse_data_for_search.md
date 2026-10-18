---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_search/03_Serve_lakehouse_data_for_search"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Search - Serve lakehouse data for search

[← How it works](<02_How_it_works.md>) · [Get started →](<04_Get_started.md>) · section 3/5 of [Lakebase Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Enable Lakebase Search to use lakebase\_vector and lakebase\_text for hybrid vector and keyword search in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can serve search over data that originates in the lakehouse, not just data written directly to Postgres. Use [synced tables](<../sync_tables/_index.md>) to sync a Unity Catalog table into Lakebase, and map its columns to search-ready Postgres types during the sync:

- Map an embedding column to a `vector(n)` column for [vector search](<../lakebase_vector/_index.md>).
- Generate a `tsvector` column from source text for [keyword search](<../lakebase_text.md>).

After the sync completes, build a `lakebase_ann` or `lakebase_bm25` index on the synced column and serve low-latency search to your applications alongside your operational data. For the mapping configuration, see [Custom type mapping for Lakebase Search](<../sync_tables/_index.md>).

## Requirements

- Postgres 16 or later
- Enabling Lakebase Search on a project is irreversible

## Enable Lakebase Search

Enable Lakebase Search in your project settings:

1. In your Lakebase project, click **Settings** in the left navigation.
2. Under **Lakebase Search**, click **Enable Lakebase Search**.

Warning

Enabling Lakebase Search:

- Restarts all computes in your project, dropping any active connections
- Makes the `lakebase_vector`, `lakebase_text`, and `lakebase_tokenizer` extensions available to install
- Cannot be turned off once enabled

## Install extensions

After enabling Lakebase Search, install the extensions in your database:

```sql
-- Required: vector search (CASCADE installs pgvector as a dependency)
CREATE EXTENSION IF NOT EXISTS lakebase_vector CASCADE;

-- Required: BM25 full-text search
CREATE EXTENSION IF NOT EXISTS lakebase_text;

-- Optional: configurable tokenization
CREATE SCHEMA IF NOT EXISTS tokenizer_ext;
CREATE EXTENSION IF NOT EXISTS lakebase_tokenizer WITH SCHEMA tokenizer_ext;
```
