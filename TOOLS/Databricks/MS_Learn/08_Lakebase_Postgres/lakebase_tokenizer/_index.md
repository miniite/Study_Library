---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_tokenizer"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# lakebase_tokenizer

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the lakebase\_tokenizer extension: configurable text tokenization for PostgreSQL full-text search in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `lakebase_tokenizer` extension adds configurable tokenization to PostgreSQL full-text search in Lakebase, including whole-word processing and morphological analysis for Chinese, Japanese, and Korean (CJK) text. Text-search configurations built with the extension work with `to_tsvector`, the `@@` operator, ranking functions, and GIN indexes. You can also use generated `tsvector` values with [`lakebase_text`](<../lakebase_text.md>) for BM25 ranking.

The extension provides the `tokenizer_wholeword` and `tokenizer_morph` templates through PostgreSQL's standard text-search dictionary interface. Use `tokenizer_wholeword` for whole-word processing, including normalization, stop words, synonyms, and English stemming. Use `tokenizer_morph` for CJK morphological analysis.

## Sections (read in order)

1. [Install](<01_Install.md>)
2. [Quick start](<02_Quick_start.md>)
3. [Template: `tokenizer_wholeword`](<03_Template_tokenizer_wholeword.md>)
4. [Template: `tokenizer_morph`](<04_Template_tokenizer_morph.md>)
