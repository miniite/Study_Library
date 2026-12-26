# Pending merge 3: starttest Q18 to Q30 (screenshot batch of 20)

Checked against the master and the study guide by content, not by number. Skipped as already present: Q20 (master Q41), Q21 (master Q44), Q22 (master Q45), Q24 (master Q42), Q25 (master Q48), Q26 (master Q38), Q27 (Change Event Streaming, confirmed earlier), Q28 (master Q49), Q31 (master Q47), Q32 (master Q24, same content, screen letter B), Q33 (master), Q34 (master). Q17 is in pending-merge-2.

| Item | Target section | Replaces master summary row |
|---|---|---|
| Q18 (GraphQL checkout, stored procedure mutation) | Section 5 or 16 (programmability and API, see Q1) | none found (study guide Q61) |
| Q19 (FOR JSON option, single row) | Section 6 (RAG and JSON) | none found (study guide Q62) |
| Q23 (vector design, 2 million rows) | Section 4 (vector search) | row 63 |
| Q29 (TenantId compliance query, top 10) | Section 4 (vector search) | row 65 |
| Q30 (full-text WHERE predicates) | Section 5 (full-text) | row 66 |

---

#### Starttest Q18 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1. The database contains a stored procedure named dbo.Procedure1. dbo.Procedure1 accepts @CustomerID, @ProductID, and @Quantity. The procedure inserts an order and updates product inventory in one transaction. Data API Builder exposes a GraphQL endpoint for App1. You need to configure the API for a checkout feature. The solution must meet the following requirements: use the existing stored procedure; pass the three input values through GraphQL; complete the database changes in one API call. Which configuration should you use?

**Options**

- A. A stored-procedure entity with parameter mappings, GraphQL operation mutation, and execute permission
- B. Table entities for the order and product tables with GraphQL relationships and table permissions
- C. A REST entity with POST enabled, parameter mappings, and execute permission
- D. A stored-procedure entity with parameter mappings, GraphQL operation query, and execute permission

**Correct answer:** A

**Rationale (shown on screen):** The correct configuration exposes the existing stored procedure as a Data API Builder entity, maps the input parameters, configures it as a GraphQL mutation, and grants execute permission because the procedure performs database changes. A GraphQL query is for read operations, table entities would not ensure both changes occur through the existing procedure in one call, and a REST entity does not satisfy the GraphQL endpoint requirement.

Screen result: B, C and D marked incorrect; A marked correct. Objective: 2.4 Integrate SQL solutions with Azure services.

---

#### Starttest Q19 (starttest.com, ITD version)

**Question**

You have a T-SQL query that returns one row of relational data for an LLM grounding prompt. The query already uses FOR JSON PATH and must preserve null properties. The downstream parser expects properties at the top level of the returned JSON value. You need to add one FOR JSON option. Which option should you add?

**Options**

- A. WITHOUT_ARRAY_WRAPPER
- B. ROOT('context')
- C. INCLUDE_NULL_VALUES
- D. FOR JSON AUTO

**Correct answer:** A

**Rationale (shown on screen):** The correct answer is to specify WITHOUT_ARRAY_WRAPPER because the query returns a single row and the application needs one JSON object, not the default JSON array that FOR JSON produces. ROOT('context') only adds a top-level wrapper element and still leaves the array in place, INCLUDE_NULL_VALUES only changes whether null properties appear in the output, and FOR JSON AUTO changes how columns are shaped into JSON based on the SELECT structure but does not remove the array wrapper.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 3.3 Design and implement RAG.

Verify this: the stem says the query "must preserve null properties", and the screen key is A (WITHOUT_ARRAY_WRAPPER). The rationale says INCLUDE_NULL_VALUES is the option that keeps nulls. Only one option may be chosen, so the key follows the screen. Check against the source before relying on it.

---

#### Starttest Q23 (starttest.com, ITD version)

**Question**

You have a SQL Server 2025 database named Database1 that contains a product catalog with 2 million rows. Product searches use title embeddings and always filter by CategoryID and Price. Testing shows that 768-dimensional and 1,536-dimensional embeddings both meet the relevance target. You need to design the vector storage and indexes. The solution must meet the following requirements: reduce vector storage and distance-computation cost; reject embeddings with an unexpected dimension count; support efficient filtering by CategoryID and Price; enable indexed cosine vector search. Which design should you implement?

**Options**

- A. Use VECTOR(768), JSON metadata for CategoryID and Price, a JSON index on the metadata, and a cosine vector index.
- B. Use VECTOR, structured CategoryID and Price columns, a B-tree index on the filters, and a cosine vector index.
- C. Use VECTOR(768), structured CategoryID and Price columns, a B-tree index on the filters, and a cosine vector index.
- D. Use VECTOR(768), structured CategoryID and Price columns, a B-tree index on the filters, and a Euclidean vector index.
- E. Use VECTOR(1536), structured CategoryID and Price columns, a B-tree index on the filters, and a cosine vector index.

**Correct answer:** C

**Rationale (shown on screen):** The correct design uses VECTOR(768) because both candidate dimensions meet the relevance target and the smaller fixed dimension reduces storage and computation while rejecting vectors with the wrong dimension. Structured filter columns with a B-tree index support efficient equality and range filtering, and a cosine vector index matches the search metric. Using 1,536 dimensions adds unnecessary storage and computation, an unconstrained VECTOR does not enforce the expected dimension count, JSON metadata is less appropriate for the stated filters, and a Euclidean vector index does not match cosine search.

Screen result: C marked correct; A, B, D and E marked incorrect. Objective: 3.2 Design and implement intelligent search.

---

#### Starttest Q29 (starttest.com, ITD version)

**Question**

You have a SQL Server 2025 database named Database1 that contains a table named dbo.Article. dbo.Article stores 2 million support articles. Each row includes TenantID and Embedding. Every search filters by TenantID, which reduces the candidate set to fewer than 4,000 rows. You need to choose a vector search pattern for a compliance workflow. The solution must meet the following requirements: return the true top 10 nearest neighbors for the tenant; allow query duration of several seconds; avoid keyword-only retrieval. Which query pattern should you implement?

**Options**

- A. Filter by TenantID, run VECTOR_SEARCH with TOP_N = 10, and return the indexed results.
- B. Filter by TenantID, calculate VECTOR_DISTANCE, and return the 10 rows ordered by distance.
- C. Filter by TenantID, run CONTAINSTABLE, and return the 10 rows ordered by rank.
- D. Filter by TenantID, run VECTOR_SEARCH with TOP_N = 100, and return the 10 closest results.

**Correct answer:** B

**Rationale (shown on screen):** The correct pattern filters by TenantID and calculates VECTOR_DISTANCE across the remaining rows because the candidate set is small and the workflow requires the true top 10 nearest neighbors. VECTOR_SEARCH uses approximate nearest-neighbor search and can miss true nearest neighbors even with a larger TOP_N, while CONTAINSTABLE performs keyword search rather than vector similarity search.

Screen result: B marked correct; A, C and D marked incorrect. Objective: 3.2 Design and implement intelligent search.

---

#### Starttest Q30 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains a table named dbo.Product. dbo.Product includes ProductID, Name, Description, and IsActive. A full-text index exists on Name and Description. You need to return active products when: Name contains the exact phrase mountain bike; Description matches related forms of ride, such as riding, rides, and rode. How should you complete the WHERE clause? Drag the appropriate predicates to the correct targets. Each predicate may be used once, more than once, or not at all. Each correct selection is worth one point.

**Predicates (choices)**

- CONTAINS(Description, N'ride')
- CONTAINS(Name, N'"mountain bike"')
- Description LIKE N'%ride%'
- FREETEXT(Description, N'ride')
- FREETEXT(Name, N'mountain bike')

**Answer area**

SELECT ProductID, Name
FROM dbo.Product
WHERE [Predicate 1]
AND [Predicate 2]
AND IsActive = 1;

**Correct answers:** Predicate 1 = CONTAINS(Name, N'"mountain bike"'); Predicate 2 = FREETEXT(Description, N'ride').

**Rationale (shown on screen):** The correct predicates use CONTAINS with quoted text for the exact phrase in Name and FREETEXT for linguistic matching of related forms in Description. FREETEXT on Name would not enforce the exact phrase, CONTAINS(Description, N'ride') would not provide the required linguistic match across related word forms, and LIKE performs pattern matching rather than full-text linguistic matching.

Verify this: the screen shows the predicate pool, but the answer area was empty in the captured image, so both placements are taken from the rationale.
