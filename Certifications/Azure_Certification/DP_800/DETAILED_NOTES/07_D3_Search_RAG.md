# D3-B. Search and RAG in detail

[Index](00_Index.md) · [← Models](06_D3_Models_Embeddings.md) · [Next: Reference →](08_Reference_Errors_and_Cautions.md) · [Short notes](../SHORT_NOTES/04_Domain3_AI.md)

---

## 1. Full-text search

> 📂 **SQL / T-SQL notes:** [CREATE FULLTEXT INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_fulltext_index_transact_sql/_index.md) · [JSON and text-search indexes](../../../../01_Databases_and_SQL/Query_Performance/Indexing/JSON_and_Text_Search_Indexes.md)  
> 🧭 **Code and when to use / skip:** [Index walkthrough](09_Index_Walkthrough.md#4-full-text-index)

```sql
CREATE FULLTEXT CATALOG ftc AS DEFAULT;
CREATE FULLTEXT INDEX ON dbo.Article (Title LANGUAGE 1033, Body LANGUAGE 1033)
  KEY INDEX PK_Article                       -- unique, single column, not null
  WITH CHANGE_TRACKING AUTO, STOPLIST = SYSTEM;
```

| Search condition | Meaning |
|---|---|
| `"mountain bike"` | exact phrase |
| `"bik*"` | prefix |
| `NEAR((bike, trail), 5)` | words within 5 terms |
| `FORMSOF(INFLECTIONAL, run)` | run, ran, running |
| `FORMSOF(THESAURUS, car)` | synonyms from the thesaurus file |
| `ISABOUT(bike WEIGHT(0.8), helmet WEIGHT(0.2))` | weighted ranking |
| `a AND NOT b` | boolean |

| No results? | Check |
|---|---|
| word is a stopword | stoplist |
| new rows missing | change tracking `MANUAL` or `OFF`, run population |

`RANK` only orders results inside one query; it is not a percentage and not comparable with vector distance.

---

## 2. Exact and approximate vector search

> 📂 **SQL / T-SQL notes:** [CREATE VECTOR INDEX](../../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/_index.md) · [Vector similarity in SQL](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/Vector_Similarity_in_SQL.md)  
> 🧭 **Code and when to use / skip:** [Index walkthrough](09_Index_Walkthrough.md#6-vector-index)

```
VECTOR_DISTANCE in ORDER BY → always exact (reads every candidate), even if an index exists
VECTOR_SEARCH               → uses the DiskANN index (approximate)
```

| Cosine distance | Meaning |
|---|---|
| 0 | same direction |
| 1 | unrelated (orthogonal) |
| 2 | opposite |

`dot` distance is the **negative** dot product, so ascending order still puts the closest first.

| Poor quality? | Try |
|---|---|
| different model for query and data | use one model |
| index metric differs from query metric | match them |
| approximate misses good rows | retrieve more candidates, measure recall against exact |
| results near but not useful | add a distance threshold, hybrid search, better chunks |

---

## 3. Hybrid search with RRF

> 📂 **SQL / T-SQL notes:** [Vector similarity in SQL](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/Vector_Similarity_in_SQL.md) · [Search relevance](../../../../01_Databases_and_SQL/NoSQL_and_NewSQL/Search_Systems/Search_Index_Internals_and_Mappings/Search_Relevance.md)

```sql
DECLARE @qv vector(1536) = AI_GENERATE_EMBEDDINGS(@q USE MODEL EmbedModel);

WITH kw AS (
  SELECT ft.[KEY] AS id, ROW_NUMBER() OVER (ORDER BY ft.[RANK] DESC) AS rnk
  FROM FREETEXTTABLE(dbo.Article, Body, @q, 50) ft),
vec AS (
  SELECT id, ROW_NUMBER() OVER (ORDER BY dist) AS rnk
  FROM (SELECT TOP (50) ArticleID AS id,
               VECTOR_DISTANCE('cosine', Embedding, @qv) AS dist
        FROM dbo.Article ORDER BY dist) x)
SELECT TOP (10) COALESCE(kw.id, vec.id) AS id,
       COALESCE(1.0 / (60 + kw.rnk), 0) + COALESCE(1.0 / (60 + vec.rnk), 0) AS score
FROM kw FULL OUTER JOIN vec ON kw.id = vec.id
ORDER BY score DESC;
```

- RRF uses positions, so the two scales never need converting.
- Smaller k (than 60) favours the top ranks more strongly.
- Weighting one side: multiply its term.
- Use `1.0`, not `1`, or integer division gives 0.

---

## 4. RAG pipeline

> 📂 **SQL / T-SQL notes:** [sp_invoke_external_rest_endpoint](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/_index.md) · [RAG metrics in SQL](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/RAG_Metrics_in_SQL.md)

```
INDEX TIME   source → clean → chunk → embed → store (text + vector + source id)
QUERY TIME   question → embed → retrieve (with security filter) → rows as JSON
             → prompt → chat model → check status → parse → return with citations
```

| Source of answer | Retrieval |
|---|---|
| counts, prices, order status | ordinary SQL query |
| policies, manuals, reviews | vector or hybrid |
| both | query both, put both in the context |

---

## 5. Calling the endpoint

> 📂 **SQL / T-SQL notes:** [sp_invoke_external_rest_endpoint](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/_index.md)

| Parameter | Note |
|---|---|
| `@url` | HTTPS; Azure SQL allows only approved Azure service domains |
| `@method` | `POST` default; also GET, PUT, PATCH, DELETE, HEAD |
| `@headers` | JSON; do not put keys here |
| `@credential` | database scoped credential |
| `@timeout` | seconds, default 30, up to 230 |
| `@retry_count` | automatic retries where supported |
| `@response OUTPUT` | JSON with `response` and `result` |
| return value | 0 on success, otherwise the HTTP status |

SQL Server needs `sp_configure 'external rest endpoint enabled', 1`.

```sql
IF @rc = 0
  SELECT JSON_VALUE(@response, '$.result.choices[0].message.content') AS answer,
         JSON_VALUE(@response, '$.result.usage.total_tokens')          AS tokens;
ELSE
  THROW 50002, 'Model call failed.', 1;
```

| Status | Meaning | Action |
|---|---|---|
| 400 | bad payload or prompt too long | validate JSON, trim context |
| 401 / 403 | credential or role | fix identity and permissions |
| 404 | wrong deployment or URL | check the address |
| 429 | rate limit | back off, raise quota |

---

## 6. Prompts and grounding

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

```
system   role, rules, "use only the context", "say you do not know", output format
context  retrieved rows as JSON, each with a source id
user     the question
```

| Setting | Effect |
|---|---|
| low `temperature` | steadier answers (not a guarantee of identical ones) |
| `max_tokens` | caps reply length and cost |
| `response_format` JSON schema | reply fits your columns |

- Build the payload with `JSON_OBJECT` / `FOR JSON`, which escapes text safely. Do not hand-concatenate JSON.
- Retrieved text can carry prompt injection: keep it in the context section, give the model no write rights, validate output before using it.
- Retrieve under the user's identity so row-level security still applies.

---

## 7. Measuring

> 📂 **SQL / T-SQL notes:** [sp_invoke_external_rest_endpoint](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/_index.md) · [RAG metrics in SQL](../../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/RAG_Metrics_in_SQL.md)

| Stage | Measure |
|---|---|
| Retrieval | recall@k, precision@k, MRR, NDCG, latency |
| Generation | groundedness (supported by context), relevance, citation correctness |

Test with a fixed set of questions before and after changing chunking, model or index.
