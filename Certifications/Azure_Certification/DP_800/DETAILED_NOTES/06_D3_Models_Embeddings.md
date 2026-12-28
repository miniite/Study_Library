# D3-A. Models, embeddings, chunking in detail

[Index](00_Index.md) · [← CI/CD](05_D2_CICD_DAB_Change_Monitoring.md) · [Next: Search and RAG →](07_D3_Search_RAG.md) · [Short notes](../SHORT_NOTES/04_Domain3_AI.md)

---

## 1. Three different "model" features

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

```
CREATE EXTERNAL MODEL + AI_GENERATE_EMBEDDINGS   → embeddings from a model endpoint
sp_invoke_external_rest_endpoint                 → any HTTPS REST API (chat completion, RAG)
PREDICT                                          → score a model stored in the database (ONNX); not for calling Azure OpenAI
```
Some third-party notes show `PREDICT` creating embeddings from an external model. Do not learn it that way.

---

## 2. External model object

> 📂 **SQL / T-SQL notes:** [Database scoped credential](../../../../TOOLS/SQL_Server/08_Operations/Security/create_database_scoped_credential_transact_sq/_index.md)

| Argument | Values / meaning |
|---|---|
| `LOCATION` | endpoint URL including deployment and API version |
| `API_FORMAT` | `'Azure OpenAI'`, `'OpenAI'`, `'Ollama'`, `'ONNX Runtime'` (availability differs by platform) |
| `MODEL_TYPE` | `EMBEDDINGS` |
| `MODEL` | model name |
| `CREDENTIAL` | database scoped credential |
| `PARAMETERS` | JSON defaults, for example `'{"dimensions":768}'` |

```sql
SELECT name, model_type_desc, location FROM sys.external_models;
ALTER EXTERNAL MODEL EmbedModel SET (MODEL = 'text-embedding-3-large');
GRANT EXECUTE ON EXTERNAL MODEL::EmbedModel TO AppRole;

-- shorter vectors for one call
SELECT AI_GENERATE_EMBEDDINGS(N'trail shoe' USE MODEL EmbedModel
       PARAMETERS CAST(N'{"dimensions":768}' AS json));
```

| Embedding model | Default dimensions |
|---|---|
| `text-embedding-ada-002` | 1,536 |
| `text-embedding-3-small` | 1,536 (can be reduced) |
| `text-embedding-3-large` | 3,072 (reduce, or use float16, to fit a `vector` column) |

**Changing model or dimensions = re-embed everything.** Vectors from different models are not comparable.

---

## 3. Chunking

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

```
Document
├── fixed size + overlap ...... simple, can cut sentences
├── sentence / paragraph ...... keeps meaning, uneven sizes
├── by heading / section ...... structured manuals
└── whole row ................. short text such as a product description
```

| Chunks too big | Chunks too small |
|---|---|
| mixed topics, weak match, costly prompt | lost context, more rows and calls |

A token is roughly 4 English characters. Models reject input above their token limit.

```sql
CREATE TABLE dbo.DocChunk (
  ChunkID int IDENTITY PRIMARY KEY,
  DocumentID int NOT NULL REFERENCES dbo.Doc(DocumentID),
  ChunkOrder int NOT NULL,
  ChunkText nvarchar(max) NOT NULL,        -- needed later for the prompt
  Embedding vector(1536) NULL,
  SourceHash varbinary(32) NULL,
  EmbeddedAt datetime2 NULL);
```

Improve embeddings by combining fields with labels before embedding:

```sql
CONCAT_WS(' | ', 'Name: ' + Name, 'Category: ' + Category, 'Details: ' + Description)
```

---

## 4. Keeping embeddings current

> 📂 **SQL / T-SQL notes:** [Vector index examples (shows AI_GENERATE_EMBEDDINGS)](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/08_Examples.md) · [DML vs DDL triggers](../../../../01_Databases_and_SQL/Database_Objects/Triggers/DML_vs_DDL_Triggers.md) · [Trigger behaviour](../../../../01_Databases_and_SQL/Database_Objects/Triggers/Triggers_Behavior_Performance_and_Alternatives.md)

```
Freshness needed?
├── same transaction ........ trigger (write waits for the model; endpoint outage hurts writes)
├── seconds ................. Change Tracking + Azure Functions SQL trigger / CES consumer
├── minutes ................. CDC or Change Tracking + scheduled job
└── daily ................... batch of rows WHERE stale
```

```
Stale row test:  source hash <> stored hash   (skips re-embedding when unrelated columns change)
Bulk load:       disable per-row triggers, load, then embed in batches
Rate limit 429:  batch, wait and retry with back-off, raise quota
```

```sql
UPDATE TOP (500) c
SET Embedding = AI_GENERATE_EMBEDDINGS(c.ChunkText USE MODEL EmbedModel),
    EmbeddedAt = SYSUTCDATETIME()
FROM dbo.DocChunk c
WHERE c.Embedding IS NULL;
```

---

## 5. Choosing a chat model

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

| Need | Look for |
|---|---|
| Image and text input | multimodal |
| Questions in other languages | multilingual |
| Reply must load into columns | structured output (JSON schema) |
| Low cost, high volume | small model |
| Multi-step reasoning | larger reasoning model |
| Private data, frequent change | RAG, not fine-tuning |

Model names are retired over time; answer by capability rather than by name.

---

## 6. Vector storage maths

> 📂 **SQL / T-SQL notes:** [CREATE VECTOR INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/_index.md) · [Vector similarity in SQL](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/Vector_Similarity_in_SQL.md)  
> 🧭 **Code and when to use / skip:** [Index walkthrough](09_Index_Walkthrough.md#6-vector-index)

```
float32:  4 bytes × 1536 ≈ 6 KB per vector  →  1 million rows ≈ 6 GB (before indexes)
float16:  half of that
```

| Function | Example |
|---|---|
| `VECTOR_NORMALIZE(v, 'norm2')` | length 1 (also `norm1`, `norminf`) |
| `VECTOR_NORM(v, 'norm2')` | returns the length |
| `VECTORPROPERTY(v, 'Dimensions')` | 1536 |
| `VECTORPROPERTY(v, 'BaseType')` | float32 / float16 |

```sql
DECLARE @v vector(3) = '[1.0, 0.5, -0.2]';   -- written as a JSON array
```
