# starttest-microsoft data practice test: DP-800 Study Guide

Sources: Sections 1 to 6 come from a 50-question practice test on starttest.com (ITD versions), captured from screenshots. Section 7 comes from examtopics.com and certlibrary.com, captured separately. All three are third-party sites. Nothing in the captures shows that these are official Microsoft practice test questions, so that status is not verified. Each item shows the question, answer options, the correct answer marked on screen, and a solution panel (Objective, What This Item Tests, Additional Reading, Rationale).

## 1. Test structure

**Items:** 50. **Format:** scenario-based. Each item opens with a business or technical situation ("You have an Azure SQL database named Database1..."), lists requirements as bullets, then asks a question.

**Item types seen:**
- Single choice (4 options, one correct): most items.
- Multi-select with a stated count: Q20 (select three), Q29 (choose two), Q46 (three actions, one point each).
- Drag-and-drop matching: Q3, Q6, Q37, Q49. Items may be used more than once or not at all.
- Dropdown answer area in a T-SQL script or configuration: Q8, Q15, Q17, Q25, Q27, Q28, Q33, Q36, Q43.
- Partial-credit notes: "Each correct selection is worth one point."

**Objective distribution (by the objective shown in each solution panel):**

| Objective | Topic | Items | Count |
|---|---|---|---|
| 1.1 | Design and implement database objects | Q22, Q23, Q25, Q34 | 4 |
| 1.2 | Implement programmability objects | Q24, Q26, Q35 | 3 |
| 1.3 | Write advanced T-SQL code | Q19, Q21, Q27, Q28, Q30, Q31, Q32 | 7 |
| 1.4 | Design and implement SQL solutions with AI-assisted tools | Q20, Q29, Q33, Q36, Q37 | 5 |
| 2.1 | Implement data security and compliance | Q4, Q9, Q11, Q12, Q15 | 5 |
| 2.2 | Optimize database performance | Q5, Q13, Q14, Q17 | 4 |
| 2.3 | Implement CI/CD with SQL Database Projects | Q2, Q3, Q18 | 3 |
| 2.4 | Integrate SQL solutions with Azure services | Q1, Q6, Q7, Q8, Q10, Q16 | 6 |
| 3.1 | Design and implement models and embeddings | Q41, Q46, Q47, Q49, Q50 | 5 |
| 3.2 | Design and implement intelligent search | Q40, Q42, Q45 | 3 |
| 3.3 | Design and implement RAG | Q38, Q39, Q43, Q44, Q48 | 5 |

**Weighting by domain:** Domain 1 (database objects, T-SQL, AI-assisted tools): 19 items. Domain 2 (security, performance, CI/CD, Azure integration): 18 items. Domain 3 (models, search, RAG): 13 items. Domain 3 is the largest AI-focused block (AI and RAG topics are spread across all of it).

## 2. Items by topic

### Domain 1: Database objects and T-SQL

**1.1 Database objects (Q22, Q23, Q25, Q34)**
- Q22: Enforce that every sales order has a valid customer. Answer: `ALTER TABLE dbo.SalesOrder ADD CONSTRAINT FK_SalesOrder_Customer FOREIGN KEY (CustomerID) REFERENCES dbo.Customer(CustomerID)`. Foreign key, not unique, index, or check constraint.
- Q23: E-commerce catalog with fixed fields and category-specific attributes. Answer: typed columns for fixed fields plus a JSON column for variable attributes.
- Q25: Nonclustered index on dbo.Orders, partitioned by `PS_OrderDate(OrderDate)`. Rationale: key on CustomerID, `INCLUDE (OrderAmount, OrderStatus)`. Key column confirmed in the fifth batch: `CustomerID`, with the partition scheme placement `PS_OrderDate(OrderDate)`.
- Q34: 600M-row EventLog, clustered rowstore PK on EventID, xml payload column. Answer: nonclustered columnstore on CreatedAt, CustomerID, Severity, DurationMs. This supports analytics without moving the PK; the xml column is excluded.

**1.2 Programmability (Q24, Q26, Q35)**
- Q24: View on Sales.Customers restricted to active customers. Answer selects CustomerID, CustomerName, Email with `WHERE IsActive = 1`.
- Q26: Reusable net-amount calculation returning DECIMAL(12,2). Answer: scalar function. Stored procedure, view, and inline TVF are wrong (the inline TVF option was the one that looked tempting).
- Q35: Order-line view. Answer: `o.UnitPrice` in the LineAmount calculation and `o.SoldToCustomerKey = c.CustomerKey` in the join. Historical lines use recorded price and sold-to customer, not current product price or active status.

**1.3 Advanced T-SQL (Q19, Q21, Q27, Q28, Q30, Q31, Q32)**
- Q19: Recursive CTE over dbo.Employee. Anchor: `ManagerID IS NULL`. Recursive join: `ManagerID` matched to prior level's `EmployeeID`.
- Q21: Find "premium" inside an interests JSON array. Answer: `JSON_CONTAINS` with an array wildcard path.
- Q27: Phone validation. Strip non-digits with `REGEXP_REPLACE(PhoneText, '\D', '')`, then `REGEXP_LIKE(PhoneDigits, '^\d{10}$')`. Option list for both functions is visible.
- Q28: Previous and next temperature per device. `LAG(Temperature, 1, Temperature)` and `LEAD(...)` over a named `WINDOW` with `PARTITION BY DeviceId ORDER BY ReadingTime, ReadingId`. Default argument keeps the first and last rows defined.
- Q30: Trailing three-row moving average per customer. Partition by CustomerID, order by OrderDate and SalesOrderID, `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`.
- Q31: Fuzzy product search. Apply indexed filters first, then keep rows where `EDIT_DISTANCE_SIMILARITY` is at least 70. EDIT_DISTANCE and JARO_WINKLER_DISTANCE return distances, not similarity percentages.
- Q32: Two CTEs. One `WITH` clause, comma-separated, defined in dependency order (ProductSales before HighValueProducts).

### Domain 2: Security, performance, CI/CD, Azure integration

**2.1 Security (Q4, Q9, Q11, Q12, Q15)**
- Q4: RLS on dbo.Orders by TenantID. Answer: filter predicate plus block predicates after insert and after update.
- Q9: App Service passwordless access to Azure SQL. Answer: Service Connector with a system-assigned managed identity.
- Q11: Always Encrypted. NationalId deterministic, BirthDate randomized, column master key in Key Vault, key access limited to the application. Answer D (number not visible in the upload).
- Q12: Role1 needs read access to dbo.Customers. Answer: `SELECT` on dbo.Customers.
- Q15: MCP server configuration. Answer: `azure-identity` auth, deny dbo.Connections and dbo.Secrets, `allowedOperations: ["read"]`. Final dropdown selections not visible.

**2.2 Performance (Q5, Q13, Q14, Q17)**
- Q5: Sales.Orders with monthly partitions. Answer: monthly partitions on OrderDate, OrderDate in the clustered key, aligned nonclustered indexes.
- Q13: Head blocker session 64, blocked sessions 78, 79, 83. Answer: terminate session 64 (KILL).
- Q14: Reporting queries that should not block writers. Answer: SNAPSHOT isolation.
- Q17: Query Performance Insight for Database1. Rationale: View = Custom, Metric = Execution count. Final dropdown selections not visible.

**2.3 CI/CD (Q2, Q3, Q18)**
- Q2: Merge conflict in Tables/Table1.sql (Column1 on main, Column2 on feature). Answer: merge main into the feature branch, keep both changes, commit, run `dotnet build`.
- Q3: Drag-and-drop feature-branch workflow. Rationale: create a feature branch before editing, commit, push to origin. Command-to-target mapping not fully captured.
- Q18: SSDT unit test expecting a SQL error. Answer: add `ExpectedSqlException` to Test1.

**2.4 Azure integration (Q1, Q6, Q7, Q8, Q10, Q16)**
- Q1: DAB config for Database1 (dbo.Order, dbo.OrderDetail, dbo.Procedure1). Answer: stored-procedure entity with execute permission, plus a one-to-many relationship from Order to OrderDetail.
- Q6: Application Insights to Workspace1 and Storage1. Answer: workspace-based AppInsights1, diagnostic setting to Storage1. Answer area partly captured.
- Q7: Environment selection in DAB. Answer: `DAB_ENVIRONMENT`.
- Q8: `dab init` options. Connection `@env('SQL_CONNECTION_STRING')`, auth `StaticWebApps`, REST path `/data`. Remaining fields not captured.
- Q10: GraphQL-only entity dbo.Table1, singular `product`, plural `products`. Options cut off.
- Q16: Expose dbo.Table1 over REST and GraphQL, read-only, minimal custom code. Answer: Data API Builder in Azure Container Apps.

### Domain 3: Models, search, RAG, AI-assisted tools

**1.4 AI-assisted tools (Q20, Q29, Q33, Q36, Q37)**
- Q20: Copilot in-scope context, select three. Answer: active T-SQL script, table and column metadata for Database1, open query-output CSV.
- Q29: GitHub Codespaces with Copilot Chat, choose two. Answer: verify Copilot and Copilot Chat are available in the codespace; create a codespace from the GitHub repository.
- Q33: VS Code MCP configuration (committed `.vscode/mcp.json`). Endpoint: nonproduction (Endpoint1). Permissions: metadata-only. Placements confirmed in the fifth batch: `Endpoint1` and metadata-only permissions.
- Q36: Fabric chat session MCP options. Answer: Microsoft Fabric MCP Server, enable only Agent1 (warehouse). Question number not visible; assumed Q36.
- Q37: Copilot instruction statements (drag-and-drop). Data access: "Bind external values as SQL parameters." Pull request: "Require pull-request workflows to complete security scans."

**3.1 Models and embeddings (Q41, Q46, Q47, Q49, Q50)**
- Q41: Replace AI_GENERATE_EMBEDDINGS with a chat call. Answer: invoke a chat endpoint with `sp_invoke_external_rest_endpoint` and parse the JSON in T-SQL. Embeddings return vectors, not categorical values.
- Q46: Point stored procedures at a new deployment without changing procedure definitions. Answer (three): alter Model1 to use the Deployment1 endpoint; grant `EXECUTE ANY EXTERNAL ENDPOINT` to Role1; create a database-scoped credential that stores the API key in `HTTPEndpointHeaders`.
- Q47: Multilingual retrieval with JSON output and no translation service. Answer: one multilingual embedding model plus a medium multilingual JSON generation model.
- Q49: Model characteristics for two text-only workloads. Embedding generation: smaller focused model. RAG answer generation: larger reasoning model. Final placement not clearly visible.
- Q50: Source columns for ticket embeddings. Answer: Title, ProblemDescription, ResolutionNotes. Exclude identifiers, status, priority, view counts, timestamps, and customer email (PII).

**3.2 Intelligent search (Q40, Q42, Q45)**
- Q40: Keyword and vector results combined into one ranking, using the vector index. Answer: FREETEXTTABLE plus VECTOR_SEARCH, full outer join, order by RRF. Never compare raw full-text scores with vector distances.
- Q42: Hybrid endpoint on dbo.Product (full-text on Description, DiskANN on DescriptionVector). Answer: same pattern as Q40.
- Q45: Exact identifiers plus synonym-based natural language, one ranked list. Answer: hybrid search with Reciprocal Rank Fusion. Semantic reranking is only a second stage, not the retrieval method.

**3.3 RAG (Q38, Q39, Q43, Q44, Q48)**
- Q38: Where RAG adds value for a procurement assistant. Answer: check a purchase request against current approval, contract, and inventory data before drafting. Summarizing a static guide and rewriting text do not need database retrieval.
- Q39: Prompt assembly. Answer: system message "answer only from provided context"; user message with delimited passage text, URLs, the question, and citation instructions.
- Q43: Save the first chat choice to `dbo.RagResponse.AnswerText` (nvarchar(max)). Answer: `DECLARE @answer nvarchar(max); SELECT @answer = GeneratedAnswer FROM OPENJSON(@response, '$.result.choices[0]') WITH (GeneratedAnswer nvarchar(max) '$.message.content'); INSERT ...`. OPENJSON with WITH keeps the full length; JSON_VALUE caps at nvarchar(4000). Dropdown selections not visible; rationale used.
- Q44: Grounded-answer call through `sp_invoke_external_rest_endpoint`. Answer: system message and user message containing `@question` and `@contextJson`, extract `$.result.choices[0].message.content`.
- Q48: Support payload with grounding instructions, the question, and context. **The answer key on screen conflicts with the rationale.** Option A (question and context only, no instructions) is marked correct. Option C (grounding instructions, question, and context) is marked incorrect, but the rationale describes C. Verify before relying on this item.

## 3. Patterns to recognise

1. **Keyword plus vector search:** FREETEXTTABLE and VECTOR_SEARCH, full outer join, RRF ordering (Q40, Q42, Q45). Distractors: inner join, summed raw scores, VECTOR_DISTANCE (it does not use the vector index), UNION ALL.
2. **Chat completions output:** `sp_invoke_external_rest_endpoint`, path `$.result.choices[0].message.content`, OPENJSON WITH for long text (Q41, Q43, Q44).
3. **RAG prompt design:** system message restricts to context, user message carries delimited passages and URLs, citation instructions (Q39, Q44, Q48).
4. **External models:** endpoint and credential changes go through ALTER EXTERNAL MODEL and database-scoped credentials. Grant EXECUTE ANY EXTERNAL ENDPOINT, not ALTER ANY EXTERNAL MODEL, for runtime access (Q46).
5. **Security guardrails for AI-generated code:** parameterize queries and require security scans in pull requests before merge (Q37).
6. **Column selection for embeddings:** include natural-language text, exclude IDs, status, timestamps, counts, and PII (Q50).
7. **Set-based T-SQL:** recursive CTEs, window frames with explicit ROWS, LAG/LEAD defaults, comma-separated CTEs (Q19, Q28, Q30, Q32).

## 4. Known gaps and open items

- **Q48:** answer key conflict (see above).
- **Q36:** question number not visible; assumed 36.
- **Q11:** number not visible.
- **Q3, Q6, Q8, Q10:** answer areas or option lists partly cut off.
- **Q15, Q17, Q25, Q27, Q28, Q33, Q43, Q49:** final dropdown or drag placements not visible; the rationale was used.
- **Q1 to Q50 numbering:** Q1 to Q11 partly inferred from upload order.

## 5. Study focus (by weight and difficulty)

- Domain 1 T-SQL (window functions, CTEs, JSON, regex, fuzzy matching) is 7 items; drill the function behaviour, not just names.
- Domain 3 RAG and search (13 items) is tightly linked: know RRF, FREETEXTTABLE, VECTOR_SEARCH, sp_invoke_external_rest_endpoint, and the response path.
- Domain 2 covers security (RLS, Always Encrypted, Service Connector), performance (isolation levels, partitioning, blocking), and DAB configuration.

## 6. Second set: new items (numbered 51 onward)

A second run of the practice test was uploaded (Q1 to Q10 on screen). Items whose content matched the first set were skipped. Numbering continues from 51.

Skipped as repeats:
- Second-run Q3 is the same question as the first-set Q15 (MCP server Server1). The dropdowns are now visible: `type` = `azure-identity`; `deniedTables` = `["dbo.Connections", "dbo.Secrets"]`.
- Second-run Q4 is the same as the first-set Q12 (SELECT on dbo.Customers).
- Second-run Q6 is the same as the first-set Q5 (monthly OrderDate partitions on PRIMARY, aligned nonclustered indexes).
- Second-run Q7 is the same as the first-set Q2 (merge conflict in Tables/Table1.sql).

**Q51 (Objective 2.2, Query Store regression analysis, drag-and-drop):** Find regressed queries: Regressed Queries. Review portal runtime trends (CPU, duration, execution count): Query Performance Insight. Distractors: Top Resource Consuming Queries, Queries With High Variation, Query Wait Statistics. Rationale: Regressed Queries compares runtime metrics across time windows; Query Performance Insight shows the portal trends.

**Q52 (Objective 2.2, deadlock recurrence, single choice):** Correct answer: update dbo.Inventory before dbo.OrderLine in usp_CancelOrder. Both procedures then lock the tables in the same order, which breaks the circular wait. Wrong: set isolation to SERIALIZABLE (raises locking and deadlock risk), set DEADLOCK_PRIORITY to LOW (only changes the victim choice), commit after updating dbo.OrderLine (breaks the atomic update).

**Q53 (Objective 2.1, auditing Server1, dropdowns):** Policy scope: Server-level auditing (covers current and future databases, with no per-database administration). Audit destination: Log Analytics workspace (KQL queries and alert rules). Wrong scope options: database-level, server and database-level, table-level. Wrong destinations: Azure Blob Storage, Event Hubs, Microsoft Purview.

**Q54 (Objective 2.1, dynamic data masking, single choice):** Correct answer: a custom text mask that exposes zero leading characters and four trailing characters. Wrong: default string mask, custom mask exposing four leading characters, email-address mask. Rationale: support agents need only the last four characters, and all leading characters must stay hidden.

**Q55 (Objective 2.4, REST caching for Entity1, dropdowns):** The correct values are TTL = 60 (one-minute cache overrides the global 5-second TTL) and cache level = L1L2 (distributed cache shared across instances). Options shown: TTL 0, 5, 60, omitted; cache level L1, L1L2, None, omitted. The final placement is not visible in the screenshots, so the rationale was used.

**Q56 (Objective 2.2, migrating Database1 to Azure SQL, single choice):** Correct answer: vCore purchasing model, Hyperscale service tier, provisioned compute. Rationale: the 6 TB database growing 1 TB a year needs Hyperscale; CPU and memory baselines map to vCore sizing; continuous workloads rule out serverless. Wrong: Hyperscale serverless, General Purpose serverless (does not meet the storage need), Business Critical provisioned (storage limit), DTU Premium (does not align with CPU and memory baselines).

Still open for this set: the final drag placements for Q51 are not visible, and the Q55 dropdown selections are not visible.

### Third batch (Q11 to Q29 on screen): new items numbered 57 onward

Skipped as repeats of earlier items:
- Q12 = first-set Q1 (DAB stored-procedure mutation, one-to-many).
- Q14 = first-set Q9 (Service Connector with system-assigned managed identity).
- Q16 = first-set Q16 (DAB read-only for Table1).
- Q20 = first-set Q41 (chat endpoint and parse JSON).
- Q21 = first-set Q44 (grounded-answer prompt with system and user messages).
- Q22 = first-set Q45 (hybrid search with RRF).
- Q24 = first-set Q42 (FREETEXTTABLE, VECTOR_SEARCH, full outer join).
- Q25 = first-set Q48 (prompt payload). **The answer key conflict is still there:** option A is marked correct, while the rationale describes option C.
- Q26 = first-set Q38 (RAG use case for App1).
- Q28 = first-set Q49 (smaller focused and larger reasoning models).

**Q57 (Objective 2.3, GitHub Actions workflow, drag-and-drop):** Deploy database project: `sqlpackage Publish`. Run integration tests: `dotnet test`. Distractors: `dotnet build`, `dotnet publish`, `sqlcmd input`, `sqlpackage Extract`. Rationale: Publish deploys the built `.dacpac`; `dotnet test` runs the C# test project; `dotnet build` only builds; `dotnet publish` packages an app. Placements aren't clearly visible, so the rationale was used.

**Q58 (Objective 2.1, removing the Azure OpenAI API key from dbo.GetEmbedding, select three):** Correct answers are:
- B: grant EXECUTE on `dbo.GetEmbedding` to a database role that contains `app-service-identity`.
- C: assign the Cognitive Services User role to the `Server1` managed identity at the `AOAI1` scope.
- E: create a database-scoped credential that uses Managed Identity for the Cognitive Services resource.

Wrong: A (credential with the API key) and D (Cognitive Services role given to `app-service-identity`, because the Azure call is made by the SQL server identity).

**Q59 (Objective 2.2, Key Lookup on dbo.Orders, single choice):** Correct answer is A, add the returned columns as included columns to `IX_Orders_CustomerID`. Wrong: `UPDATE STATISTICS ... WITH FULLSCAN` (estimates already match), `FORCESEEK` (does not remove the lookups), and an index on `OrderDate` (does not support the `CustomerID` predicate).

**Q60 (Objective 2.3, schema drift reconciliation, single choice):** Correct answer is C: compare `Database1` to `Project1`, apply only `Column1` to `Project1`, commit and build, generate a script, and publish after approval. Wrong: comparing in the other direction, applying everything to the project, and publishing a `.dacpac` extracted from the database.

**Q61 (Objective 2.4, checkout through GraphQL, single choice):** Correct answer is A, a stored-procedure entity with parameter mappings, GraphQL operation `mutation`, and `execute` permission. Wrong: table entities (cannot guarantee both writes in one call), a REST POST entity (does not meet the GraphQL requirement), and a GraphQL `query` (for reads only).

**Q62 (Objective 3.3, FOR JSON option for a single-row query, single choice):** Correct answer is A, `WITHOUT_ARRAY_WRAPPER`, so the output is one JSON object with top-level properties. Wrong: `ROOT('context')` (adds a wrapper element but keeps the array), `INCLUDE_NULL_VALUES` (changes null handling, not the array), and `FOR JSON AUTO` (a different mode, still an array).

**Q63 (Objective 3.2, vector design for a 2 million row catalog, single choice):** Correct answer is C: `VECTOR(768)`, structured `CategoryID` and `Price` columns, a B-tree index on the filters, and a cosine vector index. Rationale: 768 dimensions meet the relevance target with less storage and compute than 1,536; structured columns support efficient filtering; cosine matches the search metric. Wrong: JSON metadata (weaker for these filters), an unconstrained `VECTOR` type (no dimension check), a Euclidean index (mismatched metric), and `VECTOR(1536)` (unneeded cost).

**Q64 (Objective 3.1, keeping embeddings synchronised with article changes, single choice):** Correct answer is A, Change Event Streaming. Rationale: publishes changes in near real time, keeps embedding work outside the transaction, and supports multiple independent consumers. Wrong: Table triggers (run inside the transaction), Change Tracking (usually polled by a background process), and Change Data Capture (not the best fit for event streaming with multiple consumers).

**Q65 (Objective 3.2, compliance query, single choice):** Correct answer is B: filter by `TenantId`, calculate `VECTOR_DISTANCE` for the remaining rows, and return the 10 nearest rows ordered by distance. Rationale: the candidate set is under 4,000 rows, so exact (ENN) search is cheap and gives true nearest neighbours. Wrong: `VECTOR_SEARCH` with `TOP_N = 10` (approximate, can miss true neighbours), `CONTAINSTABLE` (keyword search, not vector similarity), and `VECTOR_SEARCH` with `TOP_N = 100` (still approximate).

### Fourth batch (Q21 to Q36 on screen): new items numbered 66 onward

Skipped as repeats of earlier items:
- Q21 = first-set Q44 (grounded-answer prompt, system and user messages, `$.result.choices[0].message.content`).
- Q22 = first-set Q45 (hybrid search with RRF).
- Q23 = Q63 (VECTOR(768), structured columns, B-tree, cosine index).
- Q24 = first-set Q42 (FREETEXTTABLE and VECTOR_SEARCH with FULL OUTER JOIN and RRF).
- Q25 = first-set Q48 (prompt payload). **The answer key conflict is still there:** option A is marked correct, while option C (grounding instructions, `@question`, `@contextJson`) is marked incorrect, although the rationale describes C.
- Q26 = first-set Q38 (RAG use case for App1: check the purchase request against live data).
- Q27 = Q64 (Change Event Streaming).
- Q28 = first-set Q49 (smaller focused and larger reasoning models).
- Q29 = Q65 (filter by TenantId, VECTOR_DISTANCE, top 10).
- Q31 = first-set Q47 (single multilingual embedding model and medium multilingual JSON generation model).
- Q34 = first-set LAG/LEAD item (PARTITION BY DeviceId, ORDER BY ReadingTime, ReadingId).
- Q35 = first-set phone-regex item (`REGEXP_REPLACE` non-digits, `^\d{10}$`).

Not added, needs checking: Q32 (view on `Sales.Customers` with `CustomerID`, `CustomerName`, `Email` where `IsActive = 1`, answer B). It may be the first-set view item from Q22 to Q26, but the first-set text is only summarised here, so the content could not be compared line by line. Confirm before adding.

**Q30 (Objective 3.2, full-text WHERE predicates, drag-and-drop):** Correct predicates are `CONTAINS(Name, N'"mountain bike"')` for the exact phrase in `Name`, and `FREETEXT(Description, N'ride')` for related word forms in `Description`. `IsActive = 1` stays fixed. Distractors: `CONTAINS(Description, N'ride')` (no linguistic forms), `FREETEXT(Name, N'mountain bike')` (does not enforce the exact phrase), and `Description LIKE N'%ride%'` (pattern match, not full-text). Placements aren't visible in the screenshot, so the rationale was used.

**Q33 (Objective 1.1, specialised table types, drag-and-drop):** Correct answers are:
- `ProvenanceEvents`: Append-only ledger table (tamper-evident, immutable after insert).
- `SensorArchive`: External table (Parquet files stay in Azure Data Lake Storage and are queried without duplication).
- `RelationshipModel`: Graph node and edge tables (multi-hop traversal).

Wrong: Updatable ledger table (allows updates and deletes), Temporal table (tracks history but does not prevent changes), and In-memory optimized table (performance, not immutability or external data). Placements aren't visible in the screenshot, so the rationale was used.

**Q36 (Objective 1.2, reusable inline table-valued function, completion of code):** Correct completion:
- The function header ends with `RETURNS TABLE`, creating an inline table-valued function.
- The call is `CROSS APPLY Sales.GetCustomerOrders(c.CustomerID, 1000.00) AS o`, so each customer row invokes the function and only customers with matching orders are returned.

Wrong: a scalar return type (cannot return a rowset), a multi-statement function (needs a declared return table variable, which the requirements forbid), `INNER JOIN` (does not invoke the function per row), `EXEC` (cannot be used as a rowset source here), and `OUTER APPLY` (keeps customers with no matching orders). The placements are confirmed from the dropdowns in the next batch: `RETURNS TABLE` and `CROSS APPLY`.

### Fifth batch (Q36 to Q47 on screen): new items numbered 69 onward

Skipped as repeats (placements confirmed where the dropdowns showed them):
- Q36 = Q68 (inline TVF; `RETURNS TABLE`, `CROSS APPLY`).
- Q37 = first-set Q19 (recursive CTE over dbo.Employee, anchor `ManagerID IS NULL`, answer D).
- Q41 = first-set Q25 (partitioned nonclustered index; key `CustomerID`, aligned to `PS_OrderDate(OrderDate)`).
- Q43 = first-set Q20 (Copilot in-scope context: active T-SQL script, table and column metadata, open query-output CSV).
- Q45 = first-set Q35 (order-line view; `o.UnitPrice`, `o.SoldToCustomerKey = c.CustomerKey`).
- Q46 = first-set Q5 (monthly OrderDate partitions, clustered key on OrderDate, aligned indexes; answer D).
- Q47 = first-set Q33 (VS Code MCP; `Endpoint1` and metadata-only permissions).

**Q38 (Objective 1.3, extracting closed-order rows per item, single choice):** Correct answer is C: extract `orderStatus` and `customer.id` with `JSON_VALUE`, then expand `items` with `CROSS APPLY OPENJSON`, so each item becomes a row with typed `sku` and `qty`. Wrong: A (`JSON_VALUE` on the array, no row expansion), B (`OPENJSON` on the root with scalar item paths, no per-item rows), and D (`JSON_QUERY` for a scalar status).

**Q39 (Objective 1.1, shared invoice numbering, single choice):** Correct answer is B, a sequence. It is independent of any table, so both invoice tables can use it, and the application can fetch the next value before validation and insert. Unused numbers are allowed when validation fails. Wrong: identity column (tied to one table and generated on insert), check constraint (validates, does not generate), and unique constraint (prevents duplicates, does not generate values).

**Q40 (Objective 1.3, extracting a product code, single choice):** Correct answer is C: `REGEXP_SUBSTR` with case-insensitive matching, returning capture group 1, so only the code after the prefix is returned. Wrong: `REGEXP_INSTR` (returns a position, not the value), `REGEXP_SUBSTR` case-sensitive (misses lowercase `sku`), and `REGEXP_SUBSTR` returning the full match (includes the prefix).

**Q42 (Objective 1.2, reusable rowset object, single choice):** Correct answer is D, an inline table-valued function: it accepts a parameter, returns a composable rowset, and needs no return table variable. Wrong: stored procedure (not usable as a rowset source), view (cannot accept the customer input), and multi-statement table-valued function (requires a declared return table variable, which the requirements forbid).

**Q44 (Objective 1.1, ReviewQueue table constraints, drag-and-drop):** Correct answers are `CHECK (Rating BETWEEN ...)` for `Rating` (the range is one of the options shown, and the cut-off placement box does not show which one) and `DEFAULT (0)` for `HelpfulVotes`. Wrong: `CHECK (HelpfulVotes >= 0)` (validates supplied values but does not populate omitted ones), `DEFAULT (1)` (wrong value), and `DEFAULT (N'Pending')` (wrong data type for an integer column). **The Rating range is not confirmed:** the rationale says the alternative range allows invalid values, so verify whether the correct range is 0 to 5 or 1 to 5.

### Sixth batch (Q46 to Q50 on screen): new items numbered 74 onward

Skipped as repeats (placements confirmed where the dropdowns showed them):
- Q46 = first-set Q5 (monthly OrderDate partitions, clustered key on OrderDate, aligned indexes; answer D).
- Q47 = first-set Q33 (VS Code MCP; `Endpoint1` and metadata-only permissions).
- Q48 = first-set Q30 (three-row trailing moving average; partition by CustomerID, order by OrderDate and SalesOrderID, `ROWS 2 PRECEDING` to `CURRENT ROW`; answer C).
- Q49 = first-set Q36 (Fabric MCP; `Microsoft Fabric MCP Server` and `Enable only Agent1`, confirmed from the dropdowns in this batch).

**Q50 (Objective 1.2, logging table schema changes, single choice):** Correct answer is D: a database-scoped DDL trigger for `DDL_TABLE_EVENTS` that writes values from `EVENTDATA()`. The event group captures create, alter, and drop table events in the current database, and `EVENTDATA()` supplies the event details and submitted T-SQL command text. Wrong: `DDL_TABLE_VIEW_EVENTS` (also captures view, index, and statistics events, which must be excluded), `CREATE_TABLE` and `ALTER_TABLE` (omits drop events), and `DDL_DATABASE_LEVEL_EVENTS` (too broad, includes security and other schema events).

## 7. Additional sources (examtopics.com and certlibrary.com)

Items in this section come from two other sites, not starttest. Neither site's official status is verified. certlibrary.com states on its own page that it does not offer real Microsoft exam questions. Numbering continues from 75. Source question numbers are shown so each item can be traced back to its page.

### 7.1 examtopics.com (Topic 2, source Q27 to Q30)

Source: examtopics.com community-vote pages. The screenshots show a banner titled "Microsoft DP-800 Actual Exam Questions" (101 questions). Community vote percentages are shown where available.

**Q75 (source Q27, Topic 2, telemetry table statements, Yes/No):** Statements about VehicleTelemetry, which uses system-versioned history, a clustered primary key, a TelemetryTimeUtc index, and a JSON index on LocationJson for latitude, longitude, and accuracy.
- Meets the partitioning requirement: marked **No**. The table is not partitioned.
- Meets the JSON property querying requirement: marked **Yes**.
- Queries that filter on `$.location.heading` use the JSON index: marked **Yes**. **Verify this.** The index covers only latitude, longitude, and accuracy, so a heading filter would not be expected to use it.

**Q76 (source Q28, Topic 2, CustomerProfiles masking and RLS, Yes/No):** The table masks FullName, EmailAddress, and PhoneNumber, and a row-level security filter uses `dbo.fn_FilterByRegion` with `SUSER_SNAME()`.
- The schema meets the security requirements for PII data: marked **Yes**.
- Administrators of the Azure SQL server can see all rows when they use an application: marked **No**. **Verify this.** Server administrators and db_owner members normally bypass RLS, which would make the statement Yes.
- The masking rules apply even when RLS filters out rows: marked **Yes**.

**Q77 (source Q29, Topic 2, drag-and-drop trigger for MaintenanceEvents):** The trigger `trgMaintenanceEvents_UpdateTimestamp` runs AFTER UPDATE and must set LastModifiedUtc on the changed row. Options: `i.MaintenanceId IS NOT NULL`, `m.LastModifiedUtc <> i.LastModifiedUtc`, `m.MaintenanceId = i.MaintenanceId`, and `m.VehicleId = i.VehicleId`.
- Answer shown for ON: `m.VehicleId = i.VehicleId`.
- Answer shown for WHERE: `m.LastModifiedUtc <> i.LastModifiedUtc`.
- **Verify the ON clause.** Joining on `MaintenanceId` would update only the changed row. Joining on `VehicleId` would update every maintenance row for that vehicle, which goes beyond the requirement.

**Q78 (source Q30, Topic 2, slow dashboard query):** The query is `SELECT VehicleId, LastUpdatedUtc, EngineStatus, BatteryHealth FROM dbo.VehicleHealthSummary WHERE FleetId = @FleetId ORDER BY LastUpdatedUtc DESC`, and the plan shows a clustered index scan.
- Answer B: on FleetId, create a nonclustered index that includes LastUpdatedUtc, EngineStatus, and BatteryHealth. Community vote 100%.
- Reasoning not captured in the screenshots. A second clustered index is not possible, so option A cannot be right.

### 7.2 certlibrary.com (source Q1 to Q4, Q6, Q13 to Q15)

Source: certlibrary.com practice page (101 questions, 7 pages). The site states that it does not offer real Microsoft exam questions. Answers are the ones shown on the "Expose correct answer" control.

**Q79 (source Q1, ingestion pipeline, multi-select):** The question text was not captured. Options shown:
- A: enable snapshot isolation on the database.
- B: use a trigger to rewrite malformed JSON.
- C: add foreign key constraints on the table.
- D: create a unique index on a hash of the payload.
- E: add a check constraint that validates the JSON structure.

Answer shown: **DE**. The rationale was not captured. Options D and E match the duplicate-payload and malformed-JSON problems in the examtopics Topic 1 case study, so this may be the same scenario. Confirm before relying on it.

**Q80 (source Q2, SQL Server 2025 managed identity, OpenAI credential, single choice):** The code creates a database-scoped credential, then calls `sys.sp_invoke_external_rest_endpoint` against an Azure OpenAI chat completions URL. The question is which statement goes at line 02 for the highest security.
- Answer B: `WITH IDENTITY = 'Managed Identity', SECRET = '{"resourceid":"<value>"}';`
- Wrong options and rationale were not captured in the screenshots.

**Q81 (source Q3, embedding maintenance, single choice):** Two million rows, changes should appear in search without a daily delay, and CPU on SalesDB must stay low.
- Answer B: enable change data capture on dbo.Articles and use an Azure Functions app to process CDC changes.
- Wrong options and rationale were not captured in the screenshots.
- Note: the starttest Q41 and Q43 items on embeddings and chat calls are different questions.

**Q82 (source Q4, Copilot and PII in Codespaces, single choice):** Policy prohibits sharing PII, secrets, and query results with any AI service, and the solution must not share actual table data.
- Answer D: ask GitHub Copilot Chat to generate the stored procedure using schema details only.
- Wrong options and rationale were not captured in the screenshots.

**Q83 (source Q6, Git feature-branch CLI script, drag-and-drop):** Update the local feature branch with main, then create a pull request.
- Answer shown, in order: `git fetch origin`, then `git merge origin/main`, then `gh pr create`, followed by the title, body, head, base, repo, and `--web` flags already in the script.
- Values not used: `gh pr merge`, `gh pr ready`, `git checkout main`, and `git pull origin main`.
- Possible repeat: starttest Q3 (section 2.3) is a drag-and-drop feature-branch item, but its command mapping was never captured. Compare the two before counting this one as new.

**Q84 (source Q13, phone number extraction from MessageRaw, drag-and-drop):** Return MessageID, RawNumber (the first phone-number match, or NULL), DigitsOnly (digits only, or NULL), and PhoneStatus (valid or Missing).
- RawNumber: `REGEXP_SUBSTR(MessageRaw, '<phone pattern>')`.
- DigitsOnly: `REGEXP_REPLACE(REGEXP_SUBSTR(MessageRaw, '<phone pattern>'), '\D', '')`.
- PhoneStatus test: `REGEXP_LIKE(MessageRaw, '<phone pattern>') = 1`, returning 'Valid' or 'Missing'.
- Wrong options and rationale were not captured in the screenshots.
- Distinct from starttest Q27, which validates a single phone string with `REGEXP_LIKE` and `'^\d{10}$'`.

**Q85 (source Q14, GraphQL SalesApi permissions for SqlUsers, hotspot, three statements):** The exhibit shows SqlUsers with the Viewer role on Workspace1. On SalesApi, "View and Edit GraphQL item" is checked, while "Run Queries and Mutations" and "Allow sharing" are not. The connection uses SSO.
- Key shows **No** for all three statements: modify data, view data through SalesAPI, and change field mappings.
- **Verify this.** The key may depend on whether "View and Edit" alone allows viewing data through the API when query permission is off.

**Q86 (source Q15, blocking cause, single choice):** Session 72 has an open transaction (open_transaction_count = 1), its input buffer shows only `BEGIN TRANSACTION UPDATE Sales.Orders`, and other sessions show blocking_session_id = 72. Timeouts stop only after session 72 is killed.
- Answer C: an explicit transaction was started but not committed or rolled back.
- Wrong options and rationale were not captured in the screenshots.

## 8. Udemy practice questions (Sets 1 to 4)

The 100 Udemy questions (Sets 1 to 4, 25 each) are in a separate document: `claude/dp-800-udemy-practice-questions.md`. They are numbered Q87 to Q186 there, and each row gives the Udemy set and question number, the Udemy result (Correct, Incorrect, or Skipped), the correct answer, and the key reason. Udemy is a third-party platform, and its official status is not verified.
