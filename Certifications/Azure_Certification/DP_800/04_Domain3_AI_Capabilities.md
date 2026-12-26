---
id: "Certifications/Azure_Certification/DP_800/04_Domain3_AI_Capabilities"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/DP_800"
tools: ["Azure", "SQL_Server"]
source: "https://youtu.be/jP38-a-waQA?t=2008"
license: "Microsoft Reactor sessions and study guide (c) Microsoft - personal study notes, do not redistribute"
---

# Domain 3: Implement AI Capabilities in Database Solutions (25-30 %)

[↑ DP-800 hub](<_index.md>) · [← Domain 2](<03_Domain2_Secure_Optimize_Deploy.md>) · [Sample questions →](<05_Sample_Questions.md>)

<!-- explainer:start -->
> The new material: external models, embeddings, intelligent (full-text, vector, hybrid) search and RAG, all from inside SQL. Even experienced SQL Server developers in the sessions called this the part needing the most work.
>
> Sources: official study guide; [Exam Tour, Module 3](https://youtu.be/jP38-a-waQA?t=2008). Entries marked *(context)* are standard background added to make the skill bullets understandable, not taken from the sessions.
<!-- explainer:end -->

Big idea: you do **not** train models. You **call existing models** (general chat models or domain-specific ones) and **ground** them with your own data so they do not hallucinate: **retrieval-augmented generation (RAG)**. Permissions and security of the user still apply to anything the AI path returns.

## 3.1 Design and implement models and embeddings

**Official skills:** evaluate external models (multimodal, multilingual, size, structured output); create and manage **external models**; choose an **embedding maintenance method**; decide which columns to embed; design **chunks**; generate embeddings.

- **External model** (sample question): a database object holding **metadata about an AI model endpoint**; not a model running inside the engine and not a copy downloaded to the server. Think "external data source for AI".
- **Embedding**: a numeric vector representing meaning; semantically close items sit close together (beach ball, umbrella, ocean). Stored in the **`vector` data type** (SQL Server 2025 and Azure SQL).
- **Which columns / chunks** *(context)*: embed the text that carries searchable meaning (title + description, not IDs); split long documents into chunks that fit the model's token limit and keep a coherent unit of meaning.
- **Keeping embeddings current**: when the source row changes, regenerate. Official options: **table triggers, Change Tracking, Azure Functions with SQL trigger binding, Logic Apps, CDC, CES, Microsoft Foundry**. (Same change-capture family as [Domain 2.4](<03_Domain2_Secure_Optimize_Deploy.md>).)
- Securing the model call: **Managed Identity** to the model endpoint (Domain 2.1).

**Library notes:** [Chunk size and retrieval quality](<../../../11_AI_and_ML/LLM_Applications/Retrieval_and_RAG/Chunk_Size_and_Retrieval_Quality.md>) · [Structure-aware chunking](<../../../11_AI_and_ML/LLM_Applications/Retrieval_and_RAG/Structure_Aware_Chunking.md>)

## 3.2 Design and implement intelligent search

**Official skills:** choose among **full-text, semantic vector, hybrid**; implement full-text; design vector data (type, **vector indexes**, size); use `VECTOR_NORMALIZE`, `VECTOR_DISTANCE`, `VECTORPROPERTY`, `VECTOR_SEARCH`; choose **ANN vs ENN**; evaluate vector index types and metrics; implement vector and **hybrid** search; **reciprocal rank fusion (RRF)**; evaluate performance.

| Concept | Meaning / exam use |
|---|---|
| Full-text search | keyword/linguistic matching. Predicates: `CONTAINS` / `FREETEXT`; **inflectional forms** (run -> running) via `FORMSOF(INFLECTIONAL, ...)` (sample question) |
| Semantic vector search | meaning-based: embed the question, find nearest vectors |
| Hybrid search | combine keyword and vector results; merge ranked lists with **RRF** *(context: score = sum of 1/(k + rank) per list)* |
| `VECTOR_DISTANCE` | computes distance between two vectors (cosine, euclidean, dot) for exact comparison; fine for small sets *(context)* |
| `VECTOR_SEARCH` | approximate nearest neighbour search that uses a **vector index**: choose it for **large tables where speed matters** (sample: 500,000 rows) |
| ENN vs ANN | **exact** nearest neighbour (always correct, scans) vs **approximate** (index, much faster, may miss a true neighbour); trade accuracy for speed *(context)* |
| `VECTOR_NORMALIZE`, `VECTORPROPERTY` | normalise vectors (unit length); inspect type, dimensions |
| Vector index | specialised index for ANN; check [Limitations and considerations](<../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/create_vector_index_transact_sql/04_Limitations_and_considerations.md>) |

Test-taking hint from the session: you can often eliminate options by reading the question carefully ("speed priority on 500,000 rows" points away from brute-force `VECTOR_DISTANCE`).

**Library notes:** [Vector similarity in SQL](<../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/Vector_Similarity_in_SQL.md>) · [Search relevance](<../../../01_Databases_and_SQL/NoSQL_and_NewSQL/Search_Systems/Search_Index_Internals_and_Mappings/Search_Relevance.md>) · [Re-ranking](<../../../11_AI_and_ML/LLM_Applications/Retrieval_and_RAG/Re-ranking.md>) · [Special indexes: full-text, JSON, vector](<../../../TOOLS/SQL_Server/02_Indexing/Special_Indexes/_index.md>) · [Query rewriting and fuzzy retrieval](<../../../11_AI_and_ML/LLM_Applications/Retrieval_and_RAG/Query_Rewriting_and_Fuzzy_Retrieval.md>)

## 3.3 Design and implement RAG

**Official skills:** identify RAG use cases; create a prompt with **`sp_invoke_external_rest_endpoint`**; convert structured data to **JSON** for the model; send results to the language model; extract the response.

RAG flow in SQL:

1. User asks a natural-language question (typos allowed).
2. Embed the question; **retrieve** the closest rows with vector/hybrid search.
3. Convert the retrieved rows to **JSON** (`FOR JSON`).
4. Build the prompt (instructions + question + JSON context) and call the LLM with `sp_invoke_external_rest_endpoint`.
5. Parse the response (`JSON_VALUE` / `OPENJSON`) and return it to the app.

Permission (sample question): the caller needs **`EXECUTE ANY EXTERNAL ENDPOINT`** to run `sp_invoke_external_rest_endpoint` (not CONTROL SERVER, not ALTER ANY DATABASE SCOPED CREDENTIAL). Endpoint credentials are held in a database scoped credential / managed identity.

**Library notes:** [RAG metrics in SQL](<../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/RAG_Metrics_in_SQL.md>) · [Re-ranking](<../../../11_AI_and_ML/LLM_Applications/Retrieval_and_RAG/Re-ranking.md>) · [JSON and XML in T-SQL](<../../../TOOLS/SQL_Server/06_T-SQL_Programming/JSON_and_XML/_index.md>)

## Self-check

1. Which data type stores embeddings? *(`vector`.)*
2. 500,000 rows, speed is the priority: `VECTOR_DISTANCE` or `VECTOR_SEARCH`? *(`VECTOR_SEARCH` with an index, accepting ANN.)*
3. What does an external model object store? *(Metadata about the model endpoint.)*
4. Which permission lets a user call `sp_invoke_external_rest_endpoint`? *(`EXECUTE ANY EXTERNAL ENDPOINT`.)*
5. Name three ways to keep embeddings in sync with source rows.
6. Why does RAG reduce hallucination? *(The model answers from retrieved, trusted rows supplied in the prompt.)*
