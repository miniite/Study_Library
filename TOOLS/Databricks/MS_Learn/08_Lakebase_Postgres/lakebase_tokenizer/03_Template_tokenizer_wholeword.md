---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_tokenizer/03_Template_tokenizer_wholeword"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# lakebase_tokenizer - Template: `tokenizer_wholeword`

[← Quick start](<02_Quick_start.md>) · [Template: `tokenizer_morph` →](<04_Template_tokenizer_morph.md>) · section 3/4 of [lakebase_tokenizer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Reference for the lakebase\_tokenizer extension: configurable text tokenization for PostgreSQL full-text search in Lakebase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-tokenizer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### How it works

For each token passed to the dictionary by PostgreSQL's text-search parser, `tokenizer_wholeword` applies these operations:

1. `Lowercase`: Convert the token to lowercase.
2. `Normalize`: Apply Unicode normalization.
3. `StripAccents`: Remove accents.
4. `EnglishPossessive`: Remove an English possessive suffix when at least one character remains.
5. `Stopwords`: Emit no lexeme and stop processing if the token matches a configured stop word. The token is omitted from the generated `tsvector`.
6. `Synonyms`: Emit the configured replacement and stop processing if the token matches a synonym.
7. `Stemmer`: If no synonym matched and stemming is enabled, apply the English stemmer.

### Add stop words and synonyms

The `tokenizer_wholeword` template can load custom stop-words and synonyms from extension-managed SQL tables `lakebase_tokenizer_stopwords` and `lakebase_tokenizer_synonyms`. The `name` column groups rows into a set that you select with the `Stopwords` or `Synonyms` dictionary option.

```sql
INSERT INTO tokenizer_ext.lakebase_tokenizer_stopwords (name, word) VALUES
  ('app_stopwords', 'the'),
  ('app_stopwords', 'and'),
  ('app_stopwords', 'or');

INSERT INTO tokenizer_ext.lakebase_tokenizer_synonyms (name, word, synonym) VALUES
  ('app_synonyms', 'usa', 'united_states'),
  ('app_synonyms', 'uk', 'united_kingdom');
```

Reference the sets when you create or alter a `tokenizer_wholeword` dictionary:

```sql
ALTER TEXT SEARCH DICTIONARY documents_dict (
  Stopwords = 'app_stopwords',
  Synonyms  = 'app_synonyms'
);
```

The extension compares stop words and synonym source words with each token after applying `Lowercase`, `Normalize`, `StripAccents`, and `EnglishPossessive`, but before applying `Stemmer`. Catalog entries are not transformed automatically, so store them in the exact form produced by those enabled options:

- With `Lowercase = 'true'`, use lowercase entries. With `Lowercase = 'false'`, capitalization must match the token.
- With `Normalize` enabled, store entries in the selected Unicode normalization form.
- With `StripAccents = 'true'`, store the accent-stripped form. For example, store `cafe` to match `café`.
- Store the form before stemming. For example, with `Stemmer = 'english'`, a `run` entry does not match `running`. Add `running` to filter or replace that token.

Set names can contain up to 256 bytes. Words and synonyms can contain up to 1024 bytes. Each named stop-word or synonym set can contain up to 100,000 rows.

A synonym replacement is emitted exactly as stored and is not processed by the stemmer. Synonyms support one replacement for each source word. To represent a multiword replacement as one lexeme, use a separator such as an underscore, as in `united_states`.

After changing a set, the owner of each dictionary that references the set must run a no-op `ALTER TEXT SEARCH DICTIONARY` to force a reload:

```sql
ALTER TEXT SEARCH DICTIONARY documents_dict (dummy);
```

The `dummy` option does not exist on `tokenizer_wholeword`. Omitting a value asks PostgreSQL to remove this nonexistent option, which invalidates the cache without changing any of the dictionary's configured options.

After reloading the dictionary, regenerate the stored `tsvector` values by rewriting the source rows:

```sql
UPDATE documents SET body = body;
```

### Roles and access

Use two roles to separate application access from tokenizer administration:

- `app_role` uses existing dictionaries. It needs `USAGE` on the relevant schemas and `SELECT` on the extension catalog tables, but it does not need to own the dictionaries.
- `tokenizer_admin` manages stop-word and synonym sets, creates and owns dictionaries and text-search configurations, and runs the reload command after changing a set.

Grant access to the extension schema and catalog tables:

```sql
GRANT USAGE ON SCHEMA tokenizer_ext TO app_role, tokenizer_admin;

GRANT SELECT ON
  tokenizer_ext.lakebase_tokenizer_stopwords,
  tokenizer_ext.lakebase_tokenizer_synonyms
TO app_role;

GRANT SELECT, INSERT, UPDATE, DELETE ON
  tokenizer_ext.lakebase_tokenizer_stopwords,
  tokenizer_ext.lakebase_tokenizer_synonyms
TO tokenizer_admin;
```

`tokenizer_admin` also needs `CREATE` on the schema where dictionaries and text-search configurations are stored. Create these objects as `tokenizer_admin`, or transfer their ownership to it. Write access to the catalog tables does not grant ownership of existing dictionaries.

### Options

Specify `tokenizer_wholeword` options in `CREATE TEXT SEARCH DICTIONARY` or `ALTER TEXT SEARCH DICTIONARY`. Option names are case-insensitive.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `Lowercase` | boolean | `true` | Converts tokens to lowercase before applying other operations. `Stemmer = 'english'` requires `Lowercase = 'true'`. |
| `Normalize` | `NFC`, `NFD`, `NFKC`, `NFKD`, or `none` | `none` | Applies the selected Unicode normalization form. This canonicalizes the representation but does not remove characters. For example, `NFC` makes precomposed `é` and `e` followed by a combining acute accent equivalent. |
| `EnglishPossessive` | boolean | `true` | Removes a trailing `'s`, `’s`, or `＇s` when at least one character precedes the suffix. A standalone suffix remains unchanged. |
| `StripAccents` | boolean | `false` | Applies NFKD normalization and removes combining marks. For example, `café` becomes `cafe`. When this option is enabled, omit `Normalize` because the NFKD step makes any separate Unicode normalization redundant. |
| `Stopwords` | set name | None | Uses the named set from `tokenizer_ext.lakebase_tokenizer_stopwords`. |
| `Synonyms` | set name | None | Uses the named set of one-to-one replacements from `tokenizer_ext.lakebase_tokenizer_synonyms`. |
| `Stemmer` | `english` | None | Uses the bundled Snowball 3.1.0 English stemmer. Omit this option to disable stemming. The stemmer does not include a stop-word list. |

### Catalog tables

| Table | Columns | Description |
| --- | --- | --- |
| `lakebase_tokenizer_stopwords` | `name text`, `word text` | Stores named stop-word sets for `tokenizer_wholeword`. The primary key is `(name, word)`. |
| `lakebase_tokenizer_synonyms` | `name text`, `word text`, `synonym text` | Stores named one-to-one replacements for `tokenizer_wholeword`. The primary key is `(name, word)`. |
