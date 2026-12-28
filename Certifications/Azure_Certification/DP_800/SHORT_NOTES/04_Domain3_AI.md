# Domain 3: AI capabilities (25-30 %)

[↑ Tracker](00_Tracker.md) · [Cram sheet](01_Must_Know_Cram.md) · [← Domain 2](03_Domain2_Secure_Optimize_Deploy.md) · [All Domain 3 questions](../DUMPS/DP800_Questions_3_AI_Capabilities.md)

"Seen" = in your question files. "Could also ask" = my suggested variants.

## The whole domain in one picture

```
 TEXT ──chunk──► EMBED (external model) ──► vector column ──► vector index
                                                   ▲
 row changes ──► change tracking / CDC / trigger ──┘  (re-embed)

 QUESTION ──embed──► search (full-text + vector → RRF) ──► top rows
          ──► FOR JSON ──► prompt ──► sp_invoke_external_rest_endpoint ──► answer
```

---

## 1. Models and credentials

> 📂 **SQL / T-SQL notes:** [Database scoped credential](../../../../TOOLS/SQL_Server/08_Operations/Security/create_database_scoped_credential_transact_sq/_index.md) · [sp_invoke_external_rest_endpoint](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/_index.md)

```
Choosing a model
├── input:    text only | multimodal (image + text)
├── language: single | multilingual (cross-language search needs this)
├── size:     small = fast, cheap (bulk embeddings, simple tasks)
│             large / reasoning = complex answers
├── vectors:  more dimensions = more storage; take the smaller if quality is close
└── output:   free text | JSON mode | structured output (enforces a schema)
```

```sql
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<strong password>';

CREATE DATABASE SCOPED CREDENTIAL [https://myai.openai.azure.com/]
  WITH IDENTITY = 'Managed Identity',
       SECRET = '{"resourceid":"https://cognitiveservices.azure.com"}';
-- key alternative: IDENTITY = 'HTTPEndpointHeaders', SECRET = '{"api-key":"..."}'

CREATE EXTERNAL MODEL EmbedModel WITH (
  LOCATION = 'https://myai.openai.azure.com/openai/deployments/<dep>/embeddings?api-version=<v>',
  API_FORMAT = 'Azure OpenAI', MODEL_TYPE = EMBEDDINGS,
  MODEL = 'text-embedding-3-small',
  CREDENTIAL = [https://myai.openai.azure.com/]);
```

| Permission | For |
|---|---|
| `EXECUTE ON EXTERNAL MODEL::name` | use the model |
| `REFERENCES ON DATABASE SCOPED CREDENTIAL::name` | use the credential |
| `EXECUTE ANY EXTERNAL ENDPOINT` | call a REST endpoint |
| Azure role "Cognitive Services OpenAI User" | lets the managed identity call Azure OpenAI |

| Asked like this (Seen) | Answer |
|---|---|
| Use a deployed model by name from T-SQL, no key in code | credential + `CREATE EXTERNAL MODEL` |
| No stored key, rotates itself | managed identity |
| Image + text, strict JSON schema | multimodal model + structured output |
| Questions and documents in different languages | multilingual embedding and generation models |
| 80,000 short rows/hour vs complex answers | small embedding model, larger reasoning model |

---

## 2. Embeddings and chunking

> 📂 **SQL / T-SQL notes:** [Vector index examples (shows AI_GENERATE_EMBEDDINGS)](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/08_Examples.md)

```
Which columns?
├── embed:        title, description, notes (meaning)
├── keep as data: id, price, date, status, category (filter/return)
└── never:        emails, secrets, noisy counters
```

```sql
UPDATE dbo.Product SET Embedding = AI_GENERATE_EMBEDDINGS(Description USE MODEL EmbedModel);

SELECT d.id, c.chunk, c.chunk_order
FROM dbo.Doc d
CROSS APPLY AI_GENERATE_CHUNKS(SOURCE = d.Body, CHUNK_TYPE = FIXED,
                               CHUNK_SIZE = 2000, OVERLAP = 25) c;
```
`CHUNK_SIZE` is characters, `OVERLAP` is percent. Common guidance is about 512 tokens with 25 % overlap; for long articles with headings, split by section with 10-15 % overlap.

| Maintenance method | Choose when |
|---|---|
| Table trigger | simple; adds cost to every write (often just sets vector to NULL) |
| Change Tracking + Azure Functions | app cannot change, low latency, only changed rows |
| CDC + Azure Functions | offload CPU, need the changed data |
| CES → Event Hubs | streaming at scale |
| Logic Apps | low-code |
| Scheduled batch | staleness acceptable |

| Asked like this (Seen) | Answer |
|---|---|
| Refresh changed rows, apps unchanged | change tracking + Functions SQL trigger |
| No CPU load on the database | CDC + Function |
| Keep in step with article edits | Change Event Streaming |
| Thousands of rows, T-SQL only | `AI_GENERATE_EMBEDDINGS` with the external model |
| Which columns to embed | the descriptive text ones |

---

## 3. Vectors, indexes, vector search

> 📂 **SQL / T-SQL notes:** [CREATE VECTOR INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/_index.md) · [Vector similarity in SQL](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/Vector_Similarity_in_SQL.md)  
> 🧭 **Code and when to use / skip:** [Index walkthrough](../DETAILED_NOTES/09_Index_Walkthrough.md#6-vector-index)

```
VECTOR(1536)              float32, 4 bytes each, max 1,998 dimensions
VECTOR(1536, float16)     2 bytes each, max 3,996 (preview)
```

| Metric | Measures | Use |
|---|---|---|
| `cosine` | angle | text embeddings (usual choice) |
| `euclidean` | straight-line distance | magnitude matters |
| `dot` | angle × length | normalized vectors |

| Function | Job |
|---|---|
| `VECTOR_DISTANCE(metric, a, b)` | exact distance |
| `VECTOR_SEARCH(...)` | approximate neighbours through the index |
| `VECTOR_NORMALIZE(v,'norm2')` | make length 1 |
| `VECTOR_NORM` | get length |
| `VECTORPROPERTY(v,'Dimensions' or 'BaseType')` | inspect |

```
Exact or approximate?
├── small table, or filter leaves a few thousand rows ... ENN: VECTOR_DISTANCE
├── millions of rows, latency budget ................... ANN: vector index + VECTOR_SEARCH
└── measuring how good ANN is ......................... run exhaustive kNN, compare (recall)
```

```sql
-- exact
SELECT TOP (10) id, VECTOR_DISTANCE('cosine', Embedding, @q) AS d
FROM dbo.Article WHERE TenantID = @t ORDER BY d;

-- approximate
CREATE VECTOR INDEX vix ON dbo.Article(Embedding) WITH (METRIC = 'cosine', TYPE = 'DiskANN');

SELECT TOP (10) WITH APPROXIMATE a.id, s.distance
FROM VECTOR_SEARCH(TABLE = dbo.Article AS a, COLUMN = Embedding,
                   SIMILAR_TO = @q, METRIC = 'cosine') AS s
ORDER BY s.distance;
```

| Vector index | Old version | Latest version |
|---|---|---|
| Syntax | `TOP_N =` inside `VECTOR_SEARCH` (deprecated) | `SELECT TOP (N) WITH APPROXIMATE` |
| `WHERE` filter | applied after, may return 0 rows | iterative, during search |
| Table writes | read-only | insert, update, delete allowed |

Index needs a clustered primary key and at least 100 rows. SQL Server 2025 needs `PREVIEW_FEATURES = ON`. Distance orders ascending.

| Asked like this (Seen) | Answer |
|---|---|
| Find dimensions and base type | `VECTORPROPERTY` |
| Store 1,536 dimensions, search fast | `VECTOR(1536)` + DiskANN |
| Selective filter returns almost nothing | recreate index at latest version |
| True top 10, small filtered set | `VECTOR_DISTANCE` with `WHERE` |
| 20M rows, strict latency | ANN index |
| Poor results with euclidean on angle model | use cosine or normalize |
| Cut storage, both sizes accurate enough | fewer dimensions |
| Compute inside Fabric | built-in vector distance |

---

## 4. Full-text and hybrid search

> 📂 **SQL / T-SQL notes:** [CREATE FULLTEXT INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_fulltext_index_transact_sql/_index.md) · [JSON and text-search indexes](../../../../01_Databases_and_SQL/Query_Performance/Indexing/JSON_and_Text_Search_Indexes.md) · [Vector similarity in SQL](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/Vector_Similarity_in_SQL.md) · [Search relevance](../../../../01_Databases_and_SQL/NoSQL_and_NewSQL/Search_Systems/Search_Index_Internals_and_Mappings/Search_Relevance.md)  
> 🧭 **Code and when to use / skip:** [Index walkthrough](../DETAILED_NOTES/09_Index_Walkthrough.md#4-full-text-index)

```
Search
├── full-text  words, phrases, codes      (BM25-style ranking)
├── vector     meaning, synonyms, other languages
└── hybrid     both lists → merged by RRF
```

| Predicate / function | Returns | Note |
|---|---|---|
| `CONTAINS` | true/false | phrase `"mountain bike"`, prefix `"bik*"`, `NEAR`, `FORMSOF(INFLECTIONAL, ride)` |
| `FREETEXT` | true/false | meaning and inflections automatically |
| `CONTAINSTABLE` | `KEY`, `RANK` (0-1000) | precise, ranked; `ISABOUT` for weights |
| `FREETEXTTABLE` | `KEY`, `RANK` | loose, ranked |

```sql
CREATE FULLTEXT CATALOG ft AS DEFAULT;
CREATE FULLTEXT INDEX ON dbo.Product(Name, Description) KEY INDEX PK_Product
  WITH CHANGE_TRACKING AUTO;           -- AUTO | MANUAL | OFF

SELECT p.ProductID, ft.[RANK]
FROM CONTAINSTABLE(dbo.Product, Description, N'"waterproof hiking boot"') ft
JOIN dbo.Product p ON p.ProductID = ft.[KEY]
ORDER BY ft.[RANK] DESC;
```

### Reciprocal rank fusion

```
keyword list ── rank ─┐
                      ├─ score = 1/(60+rank_kw) + 1/(60+rank_vec) ── sort DESC
vector list  ── rank ─┘
```
`FULL OUTER JOIN` the two ranked lists on the key and `COALESCE` the missing side to 0, so items from either list survive.

| Measure quality with | Meaning |
|---|---|
| Recall@k | share of true neighbours found |
| Precision@k | share of results that are relevant |
| NDCG | relevance **and** position (rank-aware) |
| MRR | position of first relevant result |

| Asked like this (Seen) | Answer |
|---|---|
| Exact model codes and natural language | hybrid + RRF |
| Scores on different scales | RRF |
| Did vector search improve ranking? | NDCG on labelled queries |
| Ranked phrase matches | `CONTAINSTABLE` |
| Exact phrase in name, verb forms in description | `CONTAINS` + `FREETEXT` |

---

## 5. RAG

> 📂 **SQL / T-SQL notes:** [sp_invoke_external_rest_endpoint](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/_index.md) · [RAG metrics in SQL](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/RAG_Metrics_in_SQL.md)

```
1 embed question → 2 retrieve → 3 rows to JSON → 4 build prompt → 5 call model → 6 read answer
```

```sql
DECLARE @context nvarchar(max) = (SELECT TOP (5) Name, Description FROM @hits FOR JSON PATH);

DECLARE @payload nvarchar(max) = JSON_OBJECT(
  'messages': JSON_ARRAY(
     JSON_OBJECT('role':'system', 'content':'Answer only from the context. If missing, say you do not know.'),
     JSON_OBJECT('role':'user',   'content': CONCAT('Context: ', @context, ' Question: ', @question))),
  'temperature': 0.2, 'max_tokens': 500);

DECLARE @response nvarchar(max), @rc int;
EXEC @rc = sys.sp_invoke_external_rest_endpoint
  @url = N'https://myai.openai.azure.com/openai/deployments/<chat>/chat/completions?api-version=<v>',
  @method = 'POST',
  @credential = [https://myai.openai.azure.com/],
  @payload = @payload,
  @response = @response OUTPUT;

SELECT JSON_VALUE(@response, '$.result.choices[0].message.content');
```

| Where you read the answer | Path |
|---|---|
| T-SQL REST call | `$.result.choices[0].message.content` |
| Python SDK | `response.choices[0].message.content` |
| HTTP status | `$.response.status.http.code` |

`JSON_VALUE` stops at 4,000 characters; use `OPENJSON ... WITH (col nvarchar(max))` for long answers.

| Approach | Use for |
|---|---|
| Prompt engineering | instructions, format |
| RAG | current, private facts with citations |
| Fine-tuning | consistent style and structure |

**Prompt parts:** system rules + retrieved context (with source URL) + user question. Against hallucination: "use only the context", ask for citations, low temperature.

| Asked like this (Seen) | Answer |
|---|---|
| Which feature needs database rows? | the one answering about live records, not the static guide |
| Invented product limits | restrict to retrieved passages with sources |
| Model output must fill three columns | ask for structured JSON output |
| Save the first answer text | parse `$.result.choices[0]` |
| Single `prompt` property endpoint | build instructions + context + question into it (**this item has an answer-key conflict in your files**) |
| Feed table rows to the model | JSON objects with column names |
| Policies change often, cite approved text | RAG |
| Same facts, house style | fine-tune and keep RAG |
| Multilingual reviews, valid JSON | multilingual chat model + JSON response format |

| Could also ask | Answer |
|---|---|
| Endpoint call fails for a user | missing `EXECUTE ANY EXTERNAL ENDPOINT` |
| Response too long or costly | fewer chunks, `max_tokens` |
| Answers must respect row security | retrieve under the user's context so RLS applies |

---

## Extra points

Fuller explanations: [models and embeddings](../DETAILED_NOTES/06_D3_Models_Embeddings.md) · [search and RAG](../DETAILED_NOTES/07_D3_Search_RAG.md)

```
AI_GENERATE_EMBEDDINGS ............ embeddings via external model
sp_invoke_external_rest_endpoint .. chat completion / any REST API
PREDICT ........................... score a model stored in the database
```

| Point | Remember |
|---|---|
| `text-embedding-3-small` / `large` | 1,536 / 3,072 default dimensions |
| Change model or dimensions | re-embed everything |
| `VECTOR_DISTANCE` in `ORDER BY` | exact, does not use the vector index |
| Cosine distance 0 / 1 / 2 | same / unrelated / opposite |
| REST `@timeout` | default 30 s, maximum 230 s |
| REST return value | 0 success, else HTTP status |
| 429 | rate limit: back off and retry |
| Full-text `RANK` | ordering only, not a percentage |
| RRF code | `1.0/(60+rank)`, not `1/…` |
| Skip needless re-embedding | compare a hash of the source text |
