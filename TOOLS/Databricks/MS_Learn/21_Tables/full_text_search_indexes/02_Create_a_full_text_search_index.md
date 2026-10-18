---
id: "TOOLS/Databricks/MS_Learn/21_Tables/full_text_search_indexes/02_Create_a_full_text_search_index"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full-text search indexes on Unity Catalog managed tables - Create a full-text search index

[← When to use full-text search indexes + Requirements](<01_When_to_use_full_text_search_index.md>) · [Query data using `search` and `isearch` →](<03_Query_data_using_search_and_isearc.md>) · section 2/5 of [Full-text search indexes on Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Accelerate substring and word lookups against text columns in Unity Catalog managed tables on Azure Databricks using full-text search indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes](https://learn.microsoft.com/en-us/azure/databricks/optimizations/full-text-search-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create up to four indexes on a single table, each on a different column.

Use `CREATE SEARCH INDEX` to create an index over one or more text columns. The following example indexes two text columns of an existing log table:

```sql
CREATE SEARCH INDEX log_idx
ON logs (message, error_detail);
```

The full syntax is:

```sql
CREATE SEARCH INDEX [IF NOT EXISTS] index_name
  ON table_name ( column_name [, column_name ...] )
  [OPTIONS ( option_key = option_value [, ... ] )]
```

`index_name` must be unique within the schema and can't match an existing table name.

To control how the text is tokenized, see [Options](#opts).

Warning

If `CREATE SEARCH INDEX` and `REFRESH INDEX` fail mid-execution, run `REFRESH INDEX` to recover from a partial failure.

### Options

The `OPTIONS` clause accepts these keys:

| Key | Values | Default | Description |
| --- | --- | --- | --- |
| `tokenizer` | `ngram`, `split` | `ngram` | How the text is tokenized for indexing. See [Select a tokenizer for your use case](#tokenizers). |
| `ngram_size` | integer in `[3, 10]` | `5` | Length of the n-grams produced. Only valid when `tokenizer = 'ngram'`. |
| `min_token_length` | integer `>= 1` | `3` | Minimum length of tokens to keep. Tokens shorter than this are dropped during indexing. Only valid when `tokenizer = 'split'`. |

For detailed information about invalid option errors, see [SEARCH\_INDEX\_INVALID\_PARAMETERS error condition](https://learn.microsoft.com/en-us/azure/databricks/error-messages/search-index-invalid-parameters-error-class).

### Select a tokenizer for your use case

Search indexes have 2 tokenizer options available, depending on your use case:

| Tokenizer | Use case | Description |
| --- | --- | --- |
| `ngram` | Substring matching. | Splits text into overlapping n-grams of length `ngram_size`. |
| `split` | Whole-word containment checks. | Splits text into word tokens. A token is a run of Unicode letters (`\p{L}`) and combining marks (`\p{M}`); any other character is a delimiter. |

To create an n-gram index with an n-gram size of 4:

```sql
CREATE SEARCH INDEX log_ngram_idx
  ON logs (message)
  OPTIONS (tokenizer = 'ngram', ngram_size = 4);
```

To create a `split` index with a minimum token length of 2:

```sql
CREATE SEARCH INDEX log_word_idx
  ON logs (message)
  OPTIONS (tokenizer = 'split', min_token_length = 2);
```
