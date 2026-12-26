# DP-800 questions: AI capabilities

Built from the files in `Ref/`, which are unchanged. The sources are third-party sites and none is verified as official Microsoft material.
Blocks marked PARTIAL and the summary tables do not have the full question and options. Check any "Verify" note before relying on an answer.
Starttest Q25, Q27, Q28, Q35, Q37 and Q43 have dropdown selections inferred from the rationale or an earlier summary. Starttest Q48 has an answer-key conflict: the screen marks A, the rationale describes C.
"My attempt" is the result recorded for your Udemy attempt, with the option you picked where it was wrong.

## Topics

| Topic | Question blocks | Summary-only |
|---|---|---|
| [1. External models, credentials and model choice](#1-external-models-credentials-and-model-choice) | 7 | 1 |
| [2. Embedding generation and maintenance](#2-embedding-generation-and-maintenance) | 5 | 1 |
| [3. Vector data types, vector indexes and vector search](#3-vector-data-types-vector-indexes-and-vector-search) | 11 | 0 |
| [4. Full-text and hybrid search](#4-full-text-and-hybrid-search) | 9 | 0 |
| [5. RAG pipeline, prompts and chat calls](#5-rag-pipeline-prompts-and-chat-calls) | 14 | 0 |

## 1. External models, credentials and model choice

#### 95. Udemy Set 1, Q9

**Question**

A data engineering team at a financial services company is building a semantic search solution over a SQL database in Microsoft Fabric. They want to use an Azure OpenAI Service embedding model (text-embedding-3-large) that is already deployed in their Azure subscription. The team needs to reference that deployment from T-SQL so that embeddings can be generated inside the database, without any API key or endpoint URL appearing in the queries themselves. Which approach should the team use?

**Correct answer:** Create a database-scoped credential for the Azure OpenAI endpoint, then run CREATE EXTERNAL MODEL specifying LOCATION, API_FORMAT = 'Azure OpenAI', MODEL_TYPE = EMBEDDINGS, MODEL = 'text-embedding-3-large' and CREDENTIAL, and reference the model by name from AI_GENERATE_EMBEDDINGS.

**Explanation (correct option):** Microsoft Learn documents CREATE EXTERNAL MODEL as the statement that creates a database object holding the location, authentication method and purpose of an AI model inference endpoint, and it applies to SQL database in Microsoft Fabric. AI_GENERATE_EMBEDDINGS then generates vectors by naming that external model, so the endpoint address and credential live in the object definition rather than in every query.

**Overall explanation:** Registering an externally hosted model as a database object gives the engine a governed reference to it. The Azure OpenAI resource and its deployment are provisioned in Azure first. Inside the database, a database-scoped credential is created for the endpoint (using either a managed identity or an API key), and CREATE EXTERNAL MODEL then records the LOCATION, API_FORMAT, MODEL_TYPE, MODEL and CREDENTIAL as a single named object. AI_GENERATE_EMBEDDINGS refers to that object by name, so no key or endpoint string appears in the statements that generate vectors and rotating the credential is a single administrative action. Because the external model is a database object, access to it follows the normal permission model and its metadata is visible through sys.external_models. The same model must later be used to embed query text, because vectors produced by different models are not comparable.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Store the Azure OpenAI Service API key in Azure Key Vault and paste the key into each T-SQL statement that calls the …

#### 144. Udemy Set 3, Q8

**Question**

A database in Azure SQL Database calls an external embedding model through a registered external model object. A security review requires that no API key be stored anywhere in the database or in the object definition, and that the credential used to reach the model endpoint rotate without administrator action. How should the external model's access be configured?

**Correct answer:** Configure the external model to authenticate with the database's managed identity, and grant that identity access to the model endpoint.

**Explanation (correct option):** A managed identity has no secret to store, because the platform issues and rotates its tokens automatically. Granting that identity access on the model resource supplies authorization without any key material.

**Overall explanation:** Securing a model endpoint follows the same principle as securing any other outbound dependency: remove the secret rather than hide it. A managed identity is an Entra ID principal tied to the database resource, and the platform issues short-lived tokens for it without any stored credential and without an expiry that an administrator must track. The external model object is configured to authenticate as that identity, so its definition contains an endpoint and an identity reference but no key. Authorization is then granted on the model resource by assigning the identity a suitable role, which keeps the permission narrow and auditable. This passwordless pattern is the preferred approach wherever the target service supports Entra ID authentication.

*Domain (Udemy):* Design and implement models and embeddings

*My attempt:* Correct.

#### 181. Udemy Set 4, Q20

**Question**

The same retailer now sends both a product photograph and its accompanying description to an Azure OpenAI model, and requires that every response conform exactly to a fixed schema with a defined set of category values, a numeric confidence, and no additional properties. Records that deviate from the schema currently have to be rejected and retried downstream. Which approach should the team adopt?

**Correct answer:** Use a model deployment that accepts image and text input in the same message and supply a JSON schema in the response format so generation is constrained to that exact structure.

**Explanation (correct option):** A multimodal deployment lets the photograph and the description be evaluated together in one request, which is what the classification depends on. Supplying an explicit schema rather than a general JSON instruction constrains field names, types, and permitted values, which removes the downstream rejection loop.

**Overall explanation:** Requests that combine an image with text need a deployment whose model accepts both content types in a single message, so the visual and written evidence are weighed together rather than reconciled afterwards. The second requirement is stricter than valid JSON: it demands a specific structure, and that is addressed by supplying a JSON schema in the response format so the service constrains generation to conform. This removes an entire class of downstream validation failures, since fields cannot be renamed, omitted, or invented. The schema should still be kept as tight as the business allows, with enumerated values for categorical fields, because looser schemas readmit the variability the feature is meant to eliminate. Distinguishing general JSON mode from schema-constrained output is the finer point being tested.

*Domain (Udemy):* Design and implement models and embeddings

*My attempt:* Incorrect. Picked: Raise the maximum token limit so the model has room to produce well-formed output.

#### Starttest Q46 (starttest.com, ITD version)

**Question**

You have a SQL Server 2025 database named Database1. Database1 contains an external model named Model1. Stored procedures reference Model1 to generate embeddings. An Azure OpenAI deployment named Deployment1 uses text-embedding-3-small. The deployment pipeline provides an Azure OpenAI API key. Database1 does not have a database identity configured. A database role named Role1 executes the stored procedures. You need to update Database1 so the stored procedures use Deployment1. The solution must meet the following requirements: keep the stored procedure definitions unchanged; keep the API key out of procedure code and query calls; grant Role1 only runtime invocation access. Which three actions should you perform? Each correct answer presents part of the solution.

**Options**

- A. Alter Model1 to use the Deployment1 embeddings endpoint.
- B. Grant EXECUTE ANY EXTERNAL ENDPOINT to Role1.
- C. Configure Model1 to use Managed Identity authentication.
- D. Create a new external model and update the stored procedures.
- E. Create a database-scoped credential that stores the API key by using HTTPEndpointHeaders.
- F. Grant ALTER ANY EXTERNAL MODEL to Role1.

**Correct answers:** A, B and E

**Rationale (shown on screen):** The correct actions store the API key in a database-scoped credential, alter the existing external model to point to the new embeddings deployment, and grant Role1 the runtime permission needed to call external endpoints. Creating a new model would require stored procedure changes, ALTER ANY EXTERNAL MODEL is broader than runtime invocation requires, and managed identity is not supported by the stated database configuration because no database identity is configured.

Screen result: A, B and E marked correct; C, D and F marked incorrect. Objective: 3.1 Design and implement models and embeddings.

#### Starttest Q47 (starttest.com, ITD version)

**Question**

You have an Azure SQL database application that stores product descriptions in English, Spanish, and Japanese. The application uses vector search for a RAG workflow. Users can ask questions in any supported language, and relevant product descriptions might be stored in a different language. The application will not use a translation service. You need to select an embedding model and a generation model. The solution must meet the following requirements: support cross-language retrieval; return answers in the user's language as JSON; minimize deployments, then model size. Which model selection should you make?

**Options**

- A. A single English-only embedding model and a medium multilingual JSON generation model
- B. A single multilingual embedding model and a large multilingual JSON generation model
- C. A single multilingual embedding model and a small multilingual text-only generation model
- D. A single multilingual embedding model and a medium multilingual JSON generation model
- E. One multilingual embedding model per language and a medium multilingual JSON generation model

**Correct answer:** D

**Rationale (shown on screen):** The correct selection uses a single multilingual embedding model to support cross-language retrieval with the fewest deployments and a medium multilingual JSON generation model to return structured answers in the user's language. An English-only embedding model does not support cross-language retrieval, one embedding deployment per language does not minimize deployments, a text-only generation model does not meet the JSON requirement, and a large JSON generation model is larger than necessary when a medium model meets the requirements.

Screen result: D marked correct; A, B, C and E marked incorrect. Objective: 3.1 Design and implement models and embeddings.

#### Starttest Q49 (second set, on-screen Q49)

**Question**

You have an Azure SQL database solution named Database1 that calls external models from T-SQL for two text-only workloads: an embedding workload that processes 80,000 short text rows per hour, and a RAG chat workload that answers complex support questions from retrieved article chunks. You need to choose a model characteristic for each workload. The solution must meet the following requirements: minimize latency and token cost for embedding generation; prioritize response quality for RAG answers; avoid capabilities that are unnecessary for text-only inputs. Which model characteristics should you use? Drag the appropriate characteristics to the correct workloads. Each characteristic may be used once, more than once, or not at all.

**Characteristics:** Larger context-window model; Larger reasoning model; Multimodal model; Smaller focused model; Structured-output model.

**Answer area (targets)**

- Embedding generation: Smaller focused model
- RAG answer generation: Larger reasoning model

**Rationale (shown on screen):** The embedding workload should use a smaller focused model because it processes high-volume short text and must minimize latency and token cost. The RAG answer workload should use a larger reasoning model because response quality for complex support questions is prioritized and the request volume is low. A multimodal model is unnecessary for text-only inputs, a larger context-window model is not the main requirement, and a structured-output model is useful for schema-aligned responses but is not required by either workload.

Verify this: the drop zones were not visible in the screenshots, so both answers are taken from the rationale. Objective: 3.1 Design and implement models and embeddings.

#### Starttest Q58 (second set, on-screen Q13)

**Question**

You have an Azure SQL database named DB1 on a logical server named Server1. Server1 has a system-assigned managed identity. DB1 contains a stored procedure named dbo.GetEmbedding. The procedure calls an embeddings deployment in an Azure OpenAI resource named AOAI1 by using sp_invoke_external_rest_endpoint. An Azure OpenAI API key is currently stored in application code. You need to remove the API key and secure access to dbo.GetEmbedding. The solution must meet the following requirements: use the identity of Server1 for service-to-service authentication; limit Azure permissions to AOAI1; allow only the app-service-identity database principal to start embedding requests. Which three actions should you perform? Each correct answer presents part of the solution.

**Options**

- A. Create a database-scoped credential that uses the Azure OpenAI API key.
- B. Grant EXECUTE on dbo.GetEmbedding to a database role that contains app-service-identity.
- C. Assign the Cognitive Services User role to the Server1 managed identity at the AOAI1 scope.
- D. Assign the Cognitive Services User role to app-service-identity at the AOAI1 scope.
- E. Create a database-scoped credential that uses Managed Identity for the Cognitive Services resource.

**Correct answers:** B, C and E

**Rationale (shown on screen):** The correct actions grant the SQL logical server's managed identity access to the Azure OpenAI resource, configure the database to use managed identity when invoking the external endpoint, and restrict execution of the stored procedure to a role that contains the application principal. Assigning the Azure role to app-service-identity is incorrect because the Azure OpenAI call is made by the SQL managed identity, while the application principal controls who can execute the stored procedure. Using an API-key-based credential is incorrect because the solution must remove the API key from application code and use managed identity.

Screen result: B, C and E marked correct; A and D marked incorrect. Objective: 2.1 Implement data security and compliance.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 80 | certlibrary Q2 | Database-scoped credential line for an Azure OpenAI chat call with the highest security | WITH IDENTITY = 'Managed Identity', SECRET = '{"resourceid":"<value>"}' |  |

## 2. Embedding generation and maintenance

#### 98. Udemy Set 1, Q12

**Question**

A product catalogue table in Azure SQL Database holds a description column and an embedding column derived from it. Descriptions are updated throughout the day by several applications that cannot be modified, and the embedding column must be refreshed for changed rows with low latency and without reprocessing the whole table. Which embedding maintenance method should be chosen?

**Correct answer:** Enable change tracking on the database and on the table, and have an Azure Function with an Azure SQL trigger binding regenerate embeddings for the changed rows.

**Explanation (correct option):** Microsoft Learn states that the Azure SQL trigger uses SQL change tracking functionality to monitor a table and fire a function when a row is created, updated or deleted, and that change tracking must be enabled at both the database and table level. Because the trigger polls change tracking after commit, no writing transaction is lengthened and the source applications need no modification, while embeddings are regenerated only for the rows that actually changed.

**Overall explanation:** Keeping a derived vector column current is a change-propagation problem, and the method chosen determines both latency and the impact on the writing applications. Microsoft Learn documents the Azure SQL trigger binding for Azure Functions as using SQL change tracking to detect inserts, updates and deletes, with change tracking enabled at the database and table level and the trigger polling for changes after they commit. No application code changes and no writing transaction is lengthened, which is what makes it suitable for a busy table whose writers cannot be modified. The event-driven function then regenerates vectors only for affected rows, keeping the number of model calls proportional to the change rate. Synchronous approaches that call the model from inside a trigger couple every write to the availability and latency of an external service, a computed column cannot call an external model, and a full nightly rebuild is both wasteful and too slow.

*Domain (Udemy):* Design and implement models and embeddings

*My attempt:* Correct.

#### 107. Udemy Set 1, Q21

**Question**

A retail company is building a product recommendation system using Microsoft Fabric. The data engineering team has a product catalog table with the following columns: ProductID (integer surrogate key), ProductName (text), CategoryName (text), ProductDescription (text), Price (decimal), StockQuantity (integer), LastRestockedDate (datetime), and IsDiscontinued (boolean). They plan to use the Azure OpenAI Service to generate vector embeddings that will be stored in a Fabric database and used to power semantic similarity searches. Which columns should the team include when constructing the text input for generating embeddings?

**Correct answer:** ProductName, CategoryName, and ProductDescription

**Explanation (correct option):** ProductName, CategoryName, and ProductDescription are the columns that carry rich semantic meaning about what a product is, what it does, and how it relates to other products. These text-based columns allow the Azure OpenAI Service embedding model to generate a vector that accurately represents the product's conceptual identity, enabling meaningful similarity searches between products.

**Overall explanation:** Embedding quality depends on giving the model text that actually carries meaning about the entity. Descriptive fields such as a product name, its category label, and its free-text description express what the item is and are therefore the columns that should form the embedded string. Surrogate identifiers, prices, stock counts, timestamps, and status flags carry no conceptual meaning to a language model and shift the resulting vector in ways that weaken discrimination between genuinely different products. Those attributes remain useful and are kept as separate stored fields for filtering and display rather than being folded into the text. Deciding what belongs in the embedded payload is one of the highest-impact choices in a semantic search design.

*Domain (Udemy):* Design and implement models and embeddings

*My attempt:* Correct.

#### 116. Udemy Set 2, Q5

**Question**

A developer needs to populate an embedding column for several thousand product descriptions held in Azure SQL Database, using a model deployment that has already been registered in the database as an external model. The work must be done in T-SQL without exporting the rows to an application tier. Which approach should the developer use?

**Correct answer:** Reference the registered external model from a T-SQL statement that generates embeddings for the description column and writes the resulting vectors into the embedding column.

**Explanation (correct option):** Registering the model first means the endpoint and its credential are already encapsulated, so the generating statement refers to the model by name. Producing and storing the vectors in one set-based operation keeps the data in the database and avoids an application round trip.

**Overall explanation:** Generating embeddings inside the database keeps the source text, the derived vectors, and the retrieval query in one place. The prerequisite is an external model object that encapsulates the endpoint address and the credential used to reach it, so no key or URL appears in the statement that generates the vectors. With that in place, a set-based statement can send the text column to the model and write the returned arrays into a vector column in a single operation. The same model must later be used to embed query text, because vectors produced by different models occupy different spaces and cannot be compared meaningfully. Batching matters in practice, since per-call overhead and service rate limits dominate runtime when rows are processed individually.

*Domain (Udemy):* Design and implement models and embeddings

*My attempt:* Incorrect. Picked: Export the descriptions to a file, generate embeddings with an external script, and bulk load the results back.

#### 158. Udemy Set 3, Q22

**Question**

You are designing the ingestion step for a semantic product search solution over a SQL database in Microsoft Fabric catalogue table containing ProductID, ProductName, CategoryName, ProductDescription, Price, StockQuantity, and LastRestockedDate. Users will search in natural language and will also expect to narrow results by category and price range. You must decide how to divide the columns between the text that is embedded and the data stored alongside each vector. Which approach should you use?

**Correct answer:** Embed the descriptive text columns and store the identifier, category, price, and date columns as separate retrievable and filterable fields alongside each vector.

**Explanation (correct option):** Only the columns that carry natural language meaning belong in the embedded text, because that is what similarity is computed over. Keeping the structured attributes as separate fields lets category and price act as filters and as returned metadata without polluting the vector.

**Overall explanation:** Preparing a structured table for semantic search involves deciding what similarity should actually be measured over. Embeddings capture meaning in natural language, so the text that is embedded should be limited to columns like a product name, category label, and description that a user might paraphrase in a query. Surrogate keys, prices, stock counts, and timestamps contribute no semantic signal and, when embedded, shift vectors in ways that weaken discrimination between genuinely different products. Those attributes remain valuable, so they are stored as separate fields next to the vector where they can be used as pre-filters, post-filters, and display values. Separating the semantic payload from the structured metadata is a foundational design decision for this workload.

*Domain (Udemy):* Design and implement models and embeddings

*My attempt:* Incorrect. Picked: Embed only the product identifier so that each vector maps cleanly back to a row.

#### Starttest Q50 (second set, on-screen Q50)

**Question**

You have an Azure SQL database that contains a table named dbo.Ticket. The table includes the following columns: TicketId, ProductId, Status, Priority, ViewCount, LastModifiedUtc, CustomerEmail, Title, ProblemDescription, and ResolutionNotes. You plan to generate embeddings so a support application can find semantically similar tickets. You need to choose the source columns for the embeddings. The solution must meet the following requirements: capture the issue and resolution meaning; exclude identifiers, operational metadata, and PII; keep filterable fields available outside the embedding. Which columns should you include?

**Options**

- A. Title, ProblemDescription, and ResolutionNotes
- B. ProblemDescription, Priority, and ViewCount
- C. Title, CustomerEmail, and LastModifiedUtc
- D. TicketId, ProductId, and Status

**Correct answer:** A

**Rationale (shown on screen):** The correct columns are Title, ProblemDescription, and ResolutionNotes because they contain the natural-language content that captures the ticket's semantic meaning. Identifiers, status values, priority, view counts, timestamps, and customer email either add little semantic value, are better used as filters, or introduce PII into the embedding input.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 3.1 Design and implement models and embeddings.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 81 | certlibrary Q3 | Keep embeddings updated without CPU load on SalesDB | Change data capture on dbo.Articles with an Azure Functions app |  |

## 3. Vector data types, vector indexes and vector search

#### 90. Udemy Set 1, Q4

**Question**

A developer has inherited a table in Azure SQL Database with a column that stores embeddings, but the documentation for the column is missing. Before writing retrieval code the developer must confirm the number of dimensions each stored vector holds and the base numeric type used to store its elements, using T-SQL rather than inspecting the application that populated the column. Which approach should the developer use?

**Correct answer:** Call VECTORPROPERTY on the column, requesting the dimension and base type properties.

**Explanation (correct option):** VECTORPROPERTY is the function provided specifically to report metadata about a vector value, including how many dimensions it carries and the numeric type of its elements. This answers both parts of the question directly in T-SQL.

**Overall explanation:** Working with vector columns requires knowing their shape, because a query vector whose dimensionality does not match the stored column cannot be compared. The vector property function exposes that metadata directly, reporting the declared dimension count and the base numeric type used for each element. Confirming dimensionality before generating query embeddings prevents a class of runtime errors that otherwise surface only when the first search runs. It is also useful when auditing storage cost, since dimension count multiplied by element width determines how much space each row consumes. Distinguishing the introspection function from the comparison and transformation functions in the same family is the point of this item.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Skipped.

#### 91. Udemy Set 1, Q5

**Question**

A data engineer at a retail company is building a semantic product search feature using Microsoft Fabric. Product descriptions have been converted into vector embeddings and stored in a SQL database in Microsoft Fabric table called ProductCatalog, which includes a DescriptionVector column of type VECTOR. A user submits a search query that has also been converted into a vector embedding. The engineer needs to retrieve the top 10 products whose descriptions are most semantically similar to the search query, using approximate nearest neighbor search for performance at scale. Which T-SQL approach should the engineer use?

**Correct answer:** Use the VECTOR_SEARCH table-valued function, supplying TABLE, COLUMN, SIMILAR_TO and METRIC, and issue the query as SELECT TOP (10) WITH APPROXIMATE ... ORDER BY distance to leverage the DiskANN vector index.

**Explanation (correct option):** Microsoft Learn documents VECTOR_SEARCH as the table-valued function that performs approximate nearest neighbour search using a DiskANN vector index, with the arguments TABLE, COLUMN, SIMILAR_TO and METRIC. For vector indexes created with the latest version, the number of neighbours is requested with SELECT TOP (N) WITH APPROXIMATE and the query must include ORDER BY on the returned distance column in ascending order. The deprecated TOP_N parameter is retained only for earlier index versions and raises error Msg 42274 against a latest-version index.

**Overall explanation:** Retrieving the closest vectors at scale calls for a function that can use the underlying vector index rather than one that computes a distance for every candidate row. Microsoft Learn documents VECTOR_SEARCH as the table-valued function for approximate nearest neighbour search over a DiskANN vector index; it takes TABLE, COLUMN, SIMILAR_TO and METRIC, and returns the table's columns plus a generated distance column. With latest-version vector indexes the number of neighbours is expressed as SELECT TOP (N) WITH APPROXIMATE, an ORDER BY on the distance column in ascending order is mandatory, and the older TOP_N argument is deprecated and raises an error. A scalar distance function such as VECTOR_DISTANCE remains valuable for comparing two specific vectors or for reranking a small shortlist, but placing it in an ORDER BY forces an exact kNN scan and defeats the index. Normalisation and property inspection address different problems entirely.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Correct.

#### 97. Udemy Set 1, Q11

**Question**

A data engineer at a retail company is designing a semantic search solution using Microsoft Fabric. The solution will store product embeddings generated by Azure OpenAI Service, where each embedding vector has 1,536 dimensions. The engineer needs to create a table in a SQL database in Microsoft Fabric to store these vectors and enable efficient similarity searches. Which approach correctly defines the vector column and an appropriate index to support this requirement?

**Correct answer:** Define the column using the VECTOR(1536) data type and create a vector index using CREATE VECTOR INDEX with the DISKANN index type on the column.

**Explanation (correct option):** Microsoft Fabric's SQL database in Microsoft Fabric and SQL database support the native VECTOR(n) data type, where n specifies the number of dimensions (up to 1,998), making VECTOR(1536) the appropriate declaration for text-embedding-3-large or similar 1,536-dimension embeddings from Azure OpenAI Service. The DISKANN (Disk-based Approximate Nearest Neighbor) algorithm is the supported vector index type in Microsoft Fabric for performing efficient approximate nearest neighbor (ANN) similarity searches at scale.

**Overall explanation:** Storing embeddings efficiently requires a purpose-built type rather than a generic string or binary column. The vector data type holds a fixed-length array of floating point values, and its declared length must match the dimensionality the embedding model emits so that inserts are validated at write time. Similarity search over a large collection then needs an index, because scanning and scoring every stored vector becomes prohibitively slow as row counts grow. Creating a disk-based approximate nearest neighbour index over the vector column gives sub-linear lookup at the cost of a small, tunable loss in recall. Getting the type declaration and the index type right together is what makes the solution both valid and scalable.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Define the column using the VARBINARY(MAX) data type to store serialized float arrays and create a full-text index on …

#### 137. Udemy Set 3, Q1

**Question**

A catalogue table in Azure SQL Database has a DiskANN vector index over its embedding column that was created with an earlier vector index version. A new search screen must return the nearest neighbours only among products in a single category, and that category accounts for well under one percent of the rows. Testing shows the approximate search returns very few results, or sometimes none, for these queries even though qualifying products exist. What explains this, and what is the recommended fix?

**Correct answer:** With earlier vector index versions the WHERE predicate is applied only after the vector search has returned its neighbours, so a highly selective filter removes almost all of them; recreating the index at the latest version enables iterative filtering, which applies the predicate during the search.

**Explanation (correct option):** Microsoft Learn states that with earlier vector index versions, relational predicates were applied after vector search returned a fixed number of nearest neighbours (post-filtering only), so queries could return fewer rows, or no rows, if the initial neighbours did not satisfy the filter, even when qualifying rows existed. The documented remedy is to migrate to the latest version, where predicates are applied during the vector search process and the engine keeps searching until enough qualifying rows are found.

**Overall explanation:** Approximate vector search and selective filtering interact badly under earlier vector index versions, and understanding why determines the fix. Microsoft Learn describes those earlier versions as post-filtering only: the index explores a neighbourhood of the query vector across the whole collection, returns a fixed number of nearest neighbours, and only then applies the WHERE predicate. When the predicate removes almost every candidate, few or no rows survive and the result set is far smaller than requested even though qualifying rows exist. The documented remedy is to recreate the index at the latest version, which introduces iterative filtering: predicates are evaluated during the vector search process and the engine keeps searching until it finds enough qualifying rows or exhausts the search space, so TOP (N) values no longer have to be oversampled by guesswork. Latest-version indexes are also optimizer-driven, so the engine can switch between a DiskANN seek and an exact kNN scan on its own when that is cheaper. Falling back to an exact search over the filtered subset remains a valid workaround while an index is still on an earlier version.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Correct.

#### 139. Udemy Set 3, Q3

**Question**

A team is choosing an embedding model for a semantic search feature in Azure SQL Database. One candidate produces 3,072-dimension vectors and another produces 1,536-dimension vectors with only marginally lower measured relevance on the team's labelled query set. The table will hold roughly forty million rows. Which consideration should drive the decision, and what follows from it?

**Correct answer:** Choose the smaller model, because vector storage and index size scale with dimension count multiplied by row count, and the measured quality difference does not justify doubling that cost.

**Explanation (correct option):** Each additional dimension is stored for every row, so doubling dimensionality roughly doubles the space the column and its index consume across forty million rows. When the labelled evaluation shows only a marginal quality difference, the smaller vector is the better engineering trade.

**Overall explanation:** Vector size is a first-order design decision because its cost is multiplied by every row in the table. The storage a vector column consumes is determined by the dimension count and the width of each element, so a model that emits twice as many dimensions roughly doubles both the column and the index that supports similarity search. At tens of millions of rows that difference translates into real memory and input-output pressure during search, which shows up as latency. The counterweight is retrieval quality, and the only sound way to weigh it is a measured comparison on a labelled query set rather than an assumption that larger is better. Declaring the column dimension to match the chosen model is then mandatory, since a mismatch is rejected at insert time.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Choose the larger model and store the vectors as text to save space.

#### 141. Udemy Set 3, Q5

**Question**

A catalogue table in Azure SQL Database holds twenty million embeddings and must return the ten nearest neighbours for a query vector within a strict latency budget. The team accepts that a small proportion of true nearest neighbours may occasionally be missed. Which retrieval approach should be configured?

**Correct answer:** Approximate nearest neighbour search using a vector index built over the embedding column.

**Explanation (correct option):** An approximate index navigates a structure that visits only a small fraction of the stored vectors, so query time grows far more slowly than the row count. The accepted trade is a small, tunable loss of recall relative to an exhaustive scan.

**Overall explanation:** Vector retrieval offers a deliberate choice between exhaustive and approximate search, and the right answer depends on corpus size and latency tolerance. Exhaustive search evaluates the distance to every stored vector and therefore returns the true nearest neighbours, but its cost is proportional to the number of rows. Approximate search uses a purpose-built vector index that organizes vectors so a query can converge on close neighbours after examining a small fraction of them, which keeps latency roughly stable as the table grows. The price is that a small number of true neighbours may be missed, an effect that is measurable as recall and adjustable through index and query parameters. Reserving exhaustive search for small tables and for measuring the recall of the approximate configuration is the usual practice.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Correct.

#### 157. Udemy Set 3, Q21

**Question**

Before rolling out a new embedding model, a data engineering team wants to measure how much ranking quality their production approximate vector search in Azure AI Search is losing. They plan to build a small evaluation index containing roughly 20,000 document chunks and to compute the exact set of true nearest neighbours for a fixed list of test queries, so that production results can be compared against it. Which vector search configuration should they use for the evaluation index?

**Correct answer:** Exhaustive k-nearest neighbour search, which compares the query vector against every vector in the index.

**Explanation (correct option):** Exhaustive search returns the true nearest neighbours by definition, which is exactly what a recall baseline requires. At twenty thousand vectors the linear scan cost is acceptable because the index is used for measurement rather than production traffic.

**Overall explanation:** Recall for an approximate index can only be expressed relative to the exact answer, so evaluation work needs a configuration that produces that exact answer. Exhaustive k-nearest neighbour search performs a full linear scan and therefore returns the definitive closest vectors for every query, at a cost proportional to the number of vectors stored. That cost is prohibitive for production traffic on millions of documents but entirely reasonable for a deliberately small evaluation set queried a fixed number of times. Comparing the production result list against this baseline yields a recall figure that can then be traded off against latency and memory settings. Knowing that exhaustive search has a legitimate role as a measurement tool, not just as a naive default, is what separates this item from the production sizing decision.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Hierarchical Navigable Small World with a high number of candidate connections.

#### 165. Udemy Set 4, Q4

**Question**

A team retrieving document chunks from a SQL database in Microsoft Fabric observes that results are poor for some queries. Investigation shows the retrieval code computes Euclidean distance, while the embedding model in use was trained so that semantic similarity is expressed by the angle between vectors rather than their magnitude, and the stored vectors have not been normalized. What should the team change so that retrieval ranks candidates correctly?

**Correct answer:** Compute cosine distance instead, or normalize the vectors to unit length before applying a magnitude-sensitive measure.

**Explanation (correct option):** Cosine distance compares direction and is unaffected by vector magnitude, which is what the model's training assumes. Normalizing to unit length makes Euclidean distance rank identically to cosine, so either change restores correct ordering.

**Overall explanation:** The distance measure used at query time has to match the geometry the embedding model was trained under, or the ranking it produces will not reflect semantic similarity. Most text embedding models are trained so that meaning is encoded in the direction of the vector, which makes cosine similarity the appropriate comparison and leaves magnitude irrelevant. A magnitude-sensitive measure such as Euclidean distance can then rank a longer or more emphatic passage as distant even when its meaning is close. Normalizing every vector to unit length removes magnitude from the comparison entirely, after which Euclidean distance and cosine distance produce the same ordering. Choosing the measure deliberately, and applying it consistently when documents are indexed and when queries are issued, is what keeps retrieval quality stable.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Increase the number of chunks retrieved so that relevant results are more likely to appear.

#### 169. Udemy Set 4, Q8

**Question**

A table in a SQL database in Microsoft Fabric stores document chunks together with their embedding vectors. When a clinician submits a question, a notebook generates an embedding for that question and must return the five most semantically similar chunks. The team wants the similarity computation to run inside Fabric without exporting data to an external search service. Which approach should the team use?

**Correct answer:** Use the built-in vector distance function available in Fabric to compute the distance between the query embedding and each stored vector, order by that distance, and limit the result to five rows.

**Explanation (correct option):** A built-in distance function evaluates similarity inside the engine, so no data leaves the database. Ordering by the computed distance and limiting the result yields the nearest chunks in one operation.

**Overall explanation:** Retrieval is the step that turns a question into evidence, and it works by measuring distance in embedding space rather than by matching text. Fabric provides distance functions that operate on stored vector columns, so the comparison between a query embedding and every candidate chunk happens where the data already lives. Ordering the result by the computed distance and taking a small number of rows produces the top matches, which are then inserted into the prompt as grounding context. Keeping the computation inside the database avoids the cost and governance burden of moving document text into a separate service. Understanding that similarity retrieval is a ranking operation over a distance measure is the foundation for the rest of the pipeline.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Sort the table by the chunk creation timestamp and return the five most recent rows.

#### Starttest Q63 (second set, on-screen Q23)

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

#### Starttest Q65 (second set, on-screen Q29)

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


## 4. Full-text and hybrid search

#### 120. Udemy Set 2, Q9

**Question**

A retailer stores product descriptions and their embeddings in Azure SQL Database. Users search with natural language phrases that often share no words with the description text, but they also search by exact model codes that must match precisely. The team wants one search experience that handles both. Which search approach should be implemented?

**Correct answer:** Hybrid search that combines a full-text ranking over the description with a vector distance ranking over the embeddings.

**Explanation (correct option):** The lexical component handles exact tokens such as model codes, where embeddings perform poorly. The vector component handles paraphrased and conceptual phrasing, so combining the two rankings covers both query styles in one experience.

**Overall explanation:** The two retrieval families fail in opposite directions, which is why the choice depends on the mix of query styles rather than on which technique is newer. Lexical search excels at exact tokens such as part numbers, serial codes, and rare proper nouns that an embedding model has little signal for. Vector search excels at paraphrase and conceptual similarity, where the query and the document express the same idea in different words. A hybrid approach runs both and fuses their rankings, so a query is served well regardless of which style it falls into. Deciding among full-text, vector, and hybrid based on the observed query mix is an explicit design skill for intelligent search.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: A LIKE predicate with leading and trailing wildcards over the description column.

#### 122. Udemy Set 2, Q11

**Question**

A team has implemented hybrid search in Azure SQL Database and wants to know whether adding the vector component actually improved result quality over the previous full-text-only implementation. They have assembled a set of representative queries with human-labelled relevance judgements. Which evaluation approach should they use?

**Correct answer:** Compute a rank-aware relevance metric such as normalized discounted cumulative gain for both configurations over the labelled query set and compare the scores.

**Explanation (correct option):** A rank-aware metric rewards placing highly relevant results near the top, which is what users actually experience. Running it against the same labelled queries for both configurations isolates the effect of the change.

**Overall explanation:** Evaluating retrieval requires a ground truth, which is why the labelled query set is the essential input rather than an optional extra. A rank-aware metric discounts relevance by position, so a correct result at the top of the list contributes far more than the same result at position ten, which reflects how people read result pages. Normalizing the score against the ideal ordering makes results comparable across queries of differing difficulty and across configurations. Running the same queries through both the previous and the new configuration then attributes the difference to the change rather than to query mix. Latency and cost remain worth measuring, but they answer a separate question from whether the results improved.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Inspect the raw distance values produced by the vector component.

#### 133. Udemy Set 2, Q22

**Question**

A data engineer at a retail company is building a product catalog search solution using Microsoft Fabric. The catalog contains millions of product descriptions stored in a SQL database in Microsoft Fabric, and a full-text index has been created on the description column. Users search for specific words and phrases such as "waterproof hiking boot", and the engineer must return matching products ordered from most to least relevant, using the relevance score produced by full-text search. Which T-SQL construct should the engineer use?

**Correct answer:** Use the CONTAINSTABLE function to return a rowset with KEY and RANK columns, JOIN that rowset back to the product table on the full-text key, and ORDER BY RANK descending.

**Explanation (correct option):** Microsoft Learn documents CONTAINSTABLE as a table-valued function that returns a row per match with a full-text KEY column and a relevance RANK column, using the same search conditions as the CONTAINS predicate. Joining the rowset back to the base table on the key and ordering by RANK descending produces results sorted from most to least relevant, which is what a word-and-phrase search experience needs.

**Overall explanation:** Full-text search returns a relevance score, and using it requires a function that surfaces that score as data rather than a predicate that only filters. Microsoft Learn documents four full-text constructs: the predicates CONTAINS and FREETEXT, which are used in a WHERE clause and expose no score, and the table-valued functions CONTAINSTABLE and FREETEXTTABLE, which return a KEY column and a RANK column. CONTAINS and CONTAINSTABLE match specific words and phrases, whereas FREETEXT and FREETEXTTABLE match on meaning rather than exact wording. A scenario that searches for particular words and phrases and needs a relevance ordering therefore calls for CONTAINSTABLE, joined back to the base table on the full-text key and ordered by RANK descending. Choosing between predicate and rowset form, and between the contains family and the freetext family, is the point being tested.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Use the CONTAINS predicate to filter rows where the product description matches the search terms, and apply ORDER BY on …

#### 140. Udemy Set 3, Q4

**Question**

A developer is implementing hybrid search in Azure SQL Database. A full-text query returns rows with a relevance rank, and a vector query returns rows with a distance, and the two scores are on incompatible scales that cannot be added or averaged meaningfully. The developer must merge them into a single ordered list. Which technique should be used?

**Correct answer:** Rank the results of each query independently, then combine them with reciprocal rank fusion so each document is scored from the reciprocal of its position in each list.

**Explanation (correct option):** Fusion uses only the position of a document within each list, so the incompatible raw score scales never need to be reconciled. A document that appears reasonably high in both lists outranks one that appears very high in only one.

**Overall explanation:** Fusing results from two retrieval methods is difficult precisely because their scores are not on a common scale, and attempts to rescale them are sensitive to the distribution of each individual query. Reciprocal rank fusion sidesteps the problem entirely by discarding the raw scores and using only each document's position within its own ranked list. Each document receives a contribution equal to the reciprocal of its rank plus a smoothing constant, and the contributions from both lists are summed. The effect is that documents ranked well by both methods rise to the top while a document ranked first by only one method is not automatically dominant. Because it needs no tuning to a particular score distribution, this fusion is robust across query types and is the standard way to implement hybrid ranking.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Multiply the full-text rank by the vector distance and sort ascending.

#### 154. Udemy Set 3, Q18

**Question**

A developer must write a single T-SQL statement in Azure SQL Database that returns the twenty most relevant products for a user query, considering both the wording of the description and the semantic similarity of a supplied query embedding. The table has a full-text index on the description and a vector column holding the embeddings. How should the statement be constructed?

**Correct answer:** Produce a ranked candidate set from the full-text rowset function and a second ranked candidate set from the vector search, then join the two on the key and order by their combined fused score.

**Explanation (correct option):** Generating the two candidate sets independently means neither retrieval path is constrained by the other, so lexical-only and semantic-only matches both survive. Joining on the key and ordering by the fused score then produces one list that reflects both signals.

**Overall explanation:** A hybrid statement is structured as two independent retrievals whose outputs are combined, rather than as one retrieval that constrains the other. The lexical side uses the table-valued form of the containment function, which returns a key and a relevance rank that can be ordered and joined. The semantic side uses vector search over the embedding column, which returns keys and distances and can take advantage of a vector index. Joining the two candidate sets on the primary key, typically with a full outer join so that matches found by only one method are retained, then allows a fused score to determine the final order. Applying one method as a filter before the other is the most common mistake, because it silently caps recall at whatever the first method found.

*Domain (Udemy):* Design and implement intelligent search

*My attempt:* Incorrect. Picked: Run a full-text query first and then compute vector distance only over the rows it returned.

#### Starttest Q40 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains a table named dbo.Article. dbo.Article has a full-text index on Body and a cosine vector index on BodyVector. The table contains 800,000 rows. Users report that keyword searches find exact terms, but natural-language searches miss articles that use different wording. You need to implement one retrieval workflow. The solution must meet the following requirements: include articles returned by either keyword search or vector search; produce one ranking without comparing raw full-text scores to vector distances; use the vector index for semantic candidates. Which query pattern should you use?

**Options**

- A. Use FREETEXTTABLE and VECTOR_SEARCH, join both ranked lists with an inner join, and order by an RRF score.
- B. Use FREETEXTTABLE and VECTOR_SEARCH, join both score lists with a full outer join, and order by summed raw scores.
- C. Use FREETEXTTABLE and VECTOR_SEARCH, join both ranked lists with a full outer join, and order by an RRF score.
- D. Use FREETEXTTABLE and VECTOR_DISTANCE, join both ranked lists with a left join, and order by an RRF score.

**Correct answer:** C

**Rationale:** Not captured.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 3.2 Design and implement intelligent search.

#### Starttest Q42 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains a table named dbo.Product. dbo.Product has a full-text index on Description and a DiskANN vector index on DescriptionVector. You need to implement one hybrid-search endpoint. The solution must meet the following requirements: support keyword and semantic matches; include results from either search method; use the vector index and promote results ranked highly by both methods. Which implementation should you use?

**Options**

- A. Use FREETEXTTABLE and VECTOR_SEARCH, combine results with FULL OUTER JOIN, and order by an RRF score.
- B. Use FREETEXTTABLE and VECTOR_SEARCH, combine results with INNER JOIN, and order by an RRF score.
- C. Use FREETEXTTABLE and VECTOR_DISTANCE, combine results with FULL OUTER JOIN, and order by an RRF score.
- D. Use FREETEXTTABLE and VECTOR_SEARCH, combine results with UNION ALL, and order by summed raw scores.

**Correct answer:** A

**Rationale (shown on screen):** The correct implementation uses FREETEXTTABLE for keyword matches, VECTOR_SEARCH for indexed semantic candidates, FULL OUTER JOIN to include results from either method, and RRF to promote results that rank highly in both lists. INNER JOIN excludes results found by only one method, VECTOR_DISTANCE does not use the vector index for candidate retrieval, and summed raw scores mixes incompatible ranking signals.

Screen result: B, C and D marked incorrect; A marked correct. Objective: 3.2 Design and implement intelligent search.

#### Starttest Q45 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains product catalog data. You need to implement search for the catalog. The solution must meet the following requirements: support exact product identifiers; support natural-language queries that use synonyms; return results in a single ranked list. Which search approach should you use?

**Options**

- A. full-text search with BM25
- B. hybrid search with Reciprocal Rank Fusion
- C. semantic reranking with a cross-encoder
- D. vector search over embeddings

**Correct answer:** B

**Rationale (shown on screen):** The correct answer is hybrid search with Reciprocal Rank Fusion because the requirement combines two different retrieval needs: exact product identifiers and natural-language synonym matching, with all results returned in one ranked list. Full-text search alone would miss synonym-based queries, vector search alone would be weak on exact identifiers, and semantic reranking is not the primary retrieval method because it only reranks candidates after an initial retrieval stage.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 3.2 Design and implement intelligent search.

#### Starttest Q66 (second set, on-screen Q30)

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


## 5. RAG pipeline, prompts and chat calls

#### 110. Udemy Set 1, Q24

**Question**

You are building a Retrieval-Augmented Generation (RAG) solution in Microsoft Fabric using Azure OpenAI Service. After retrieving relevant document chunks with a vector search over the embedding column and passing them to the language model, you need to extract only the final answer text from the model's response object to store in a SQL database in Microsoft Fabric table. The Azure OpenAI Service chat completion API returns a response object. Which property path correctly extracts the generated answer text from this response object?

**Correct answer:** response.choices[0].message.content

**Explanation (correct option):** The Azure OpenAI Service chat completions API returns a response object where the generated text is accessed via response.choices[0].message.content. The choices array contains one or more completion candidates, and message.content holds the actual text generated by the language model, which is the standard structure for chat-based models such as GPT-4.

**Overall explanation:** The chat completions response is a structured object rather than a plain string, and extracting the answer means navigating that structure correctly. The response contains a choices collection because the service can be asked to return more than one candidate completion, so the first element is selected explicitly. Each choice carries a message object that holds the role and the generated text, and the text itself lives in the content property of that message. Reading the value from that path yields the answer alone, without the metadata that surrounds it. Handling the case where the collection is empty or the request was filtered is also necessary before persisting the result downstream.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)

*My attempt:* Correct.

#### 111. Udemy Set 1, Q25

**Question**

You are a data engineer at a retail company building a retrieval-augmented generation (RAG) solution in Microsoft Fabric. You need to use the sys.sp_invoke_external_rest_endpoint system stored procedure within a SQL database in Microsoft Fabric to send a user question along with retrieved product context to the Azure OpenAI Service chat completions API. The retrieved context has already been stored in a variable @context (nvarchar), and the user question is stored in @question (nvarchar). Which T-SQL code correctly constructs and sends the prompt to the Azure OpenAI Service endpoint?

**Correct answer:** DECLARE @payload NVARCHAR(MAX) = JSON_OBJECT( 'messages': JSON_ARRAY( JSON_OBJECT('role': 'system', 'content': 'You are a helpful assistant.'), JSON_OBJECT('role': 'user', 'content': @context + ' ' + @question) ), 'max_tokens': 500);EXEC sys.sp_invoke_external_rest_endpoint @url = 'https://&lt;your-resource&gt;.openai.azure.com/openai/deployments/&lt;deployment&gt;/chat/completions?api-version=2024-02-01', @method = 'POST', @payload = @payload, @credential = [https://&lt;your-resource&gt;.openai.azure.com], @response = @response OUTPUT;

**Explanation (correct option):** This option correctly uses the POST HTTP method required by the Azure OpenAI Service chat completions API, constructs the payload using the messages array format expected by the chat completions endpoint, and includes the @credential parameter referencing a database-scoped credential — which is required by sp_invoke_external_rest_endpoint to authenticate securely to external endpoints.

**Overall explanation:** Calling an external service from Transact-SQL requires three things to line up: the payload, the method, and the credential. The chat completions interface expects a JSON body containing a messages array in which the retrieved context and the user question are supplied as message objects, so the payload has to be constructed in that shape rather than as a flat prompt string. The call must be issued as a POST, since the request carries a body. Authentication is supplied through a database-scoped credential referenced by the procedure's credential parameter, which keeps the key out of the statement text and out of any code that calls it. Assembling all three correctly is what makes the call succeed rather than return an authentication or schema error.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)

*My attempt:* Incorrect. Picked: DECLARE @payload NVARCHAR(MAX) = JSON_OBJECT( 'messages': JSON_ARRAY( JSON_OBJECT('role': 'system', 'content': 'You are …

#### 119. Udemy Set 2, Q8

**Question**

A data engineer at a financial services company is building a RAG solution using Microsoft Fabric. The solution retrieves relevant document chunks with a vector search over an embedding column and must pass them to Azure OpenAI Service to generate a response. The engineer needs to construct the prompt payload that will be sent to the Azure OpenAI Service chat completions endpoint. Which approach should the engineer use to correctly incorporate the retrieved chunks into the language model request?

**Correct answer:** Combine the retrieved document chunks and the user's question into a structured messages array, placing the chunks as context within the system or user message before invoking the Azure OpenAI Service chat completions endpoint.

**Explanation (correct option):** In a RAG pattern, retrieved document chunks must be injected directly into the prompt payload sent to the language model. By constructing a messages array that includes the retrieved context (typically in the system message or as part of the user message) alongside the user's question, the model can ground its response in the retrieved information when calling the Azure OpenAI Service chat completions endpoint.

**Overall explanation:** The defining move in retrieval-augmented generation is that retrieved text is injected into the request at inference time rather than learned by the model. Practically, this means composing a messages array in which the retrieved chunks are placed as context, typically in a system message that also states how the model should use them, with the user question supplied as a separate message. Keeping the context and the question in distinct messages makes the model's task explicit and makes it easier to instruct it to answer only from the supplied material. The amount of context included has to be bounded by the model's context window, which is why retrieval returns a small number of chunks rather than every candidate. This construction step is where grounding is actually enforced.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)

*My attempt:* Incorrect. Picked: Store the retrieved document chunks in a SQL database in Microsoft Fabric table and pass only the table name to the …

#### 135. Udemy Set 2, Q24

**Question**

You are building a Retrieval-Augmented Generation (RAG) solution in Microsoft Fabric using Azure OpenAI Service embeddings. Your source data consists of lengthy technical support articles, each averaging 4,000 tokens. You need to design a chunking strategy that maximizes retrieval accuracy while ensuring that each chunk fits within the token limit of the text-embedding-3-large model (8,191 tokens). Users frequently ask questions that require understanding a specific procedure described within a single section of an article. Which chunking strategy should you implement?

**Correct answer:** Split each article into section-based chunks aligned to headings or logical boundaries, with a 10–15% token overlap between adjacent chunks.

**Explanation (correct option):** Section-based chunking aligns chunk boundaries with the logical structure of the document, ensuring that each chunk represents a coherent topic or procedure. Adding a 10–15% token overlap between adjacent chunks preserves context at boundaries, preventing information loss when a procedure spans the end of one section and the beginning of another, which directly improves retrieval precision.

**Overall explanation:** Chunking determines what the retrieval step can return, so it has to balance semantic completeness against the embedding model's input limit. Splitting on the document's own logical sections keeps each chunk internally coherent, which matters when users ask about a procedure that is described in one place. Section-sized chunks also sit far below the model's token ceiling, so no truncation occurs and each vector represents a focused topic. Adding a small overlap between adjacent chunks preserves context that would otherwise be lost at a boundary, so a sentence split across two chunks still retrieves correctly. Chunks that are too large dilute the embedding with unrelated content, while chunks that are too small lose the surrounding context a reader needs.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)

*My attempt:* Incorrect. Picked: Split each article into individual sentences and embed each sentence independently as a separate chunk.

#### 145. Udemy Set 3, Q9

**Question**

A financial services company wants an assistant that answers employee questions about internal compliance policies. The policy documents are revised frequently, answers must cite content the company has approved, and the assistant must not rely on the language model's pre-trained knowledge. Which solution design meets these requirements?

**Correct answer:** Index the approved policy documents in a search service and have the assistant retrieve the most relevant chunks at query time, then pass them to the language model as grounding context.

**Explanation (correct option):** Retrieval at query time means the assistant always reads whatever version is currently indexed, so policy revisions take effect as soon as the index updates. Passing the retrieved text as context also lets the response reference the specific source passages.

**Overall explanation:** Retrieval-augmented generation separates what the model knows from what it is told, which is precisely what a frequently changing document corpus requires. Documents are chunked, embedded, and indexed once, and each user question triggers a retrieval step that returns the passages most relevant to it. Those passages are inserted into the prompt so the model reasons over supplied evidence rather than over memorized training data, which both improves currency and makes the origin of an answer traceable. Updating a policy therefore means reindexing a document rather than retraining a model, which keeps operational cost proportional to content change. This grounding property is why the pattern is chosen for regulated content.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)

*My attempt:* Incorrect. Picked: Fine-tune a base language model on the current policy documents and redeploy it whenever policies change.

#### 150. Udemy Set 3, Q14

**Question**

A financial services company has a working retrieval-augmented generation assistant over its policy library. A second requirement now arrives: the assistant's responses must consistently follow the firm's house style, use a fixed set of internal terminology, and always return answers in a defined section structure. The underlying facts still change weekly and must continue to come from the document library. Which approach should the team take for the new requirement?

**Correct answer:** Fine-tune the model on examples of correctly styled and structured answers while keeping retrieval as the source of factual content.

**Explanation (correct option):** Fine-tuning is effective for teaching consistent form, tone, and vocabulary because those properties are stable rather than volatile. Retrieval continues to supply the changing facts, so the two techniques address different parts of the problem.

**Overall explanation:** Retrieval and fine-tuning solve complementary problems, and choosing between them depends on whether the requirement concerns knowledge or behaviour. Volatile facts belong in a retrieval index because reindexing is cheap and the model reads them fresh on every request. Stable characteristics such as tone, terminology, and response structure are behavioural, and fine-tuning on curated examples teaches them far more reliably than instructions repeated in every prompt. Combining the two keeps the assistant current on policy while making its output predictable in form. Recognizing that these techniques are layered rather than alternatives is the discrimination this item tests.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)

*My attempt:* Incorrect. Picked: Replace retrieval with fine-tuning so that both the style and the policy content live in the model.

#### 153. Udemy Set 3, Q17

**Question**

You are building a retrieval-augmented generation solution over a sales table in a SQL database in Microsoft Fabric containing OrderID, CustomerName, ProductName, Quantity, UnitPrice, and OrderDate. You need to convert each row into a form that can be passed to a language model as context, so that the model can tell which value belongs to which attribute. Which approach should you use in a Fabric notebook?

**Correct answer:** Convert each Spark row to a dictionary and serialize it to a JSON object so every value is labelled with its column name.

**Explanation (correct option):** Serializing to JSON keeps each value paired with its field name, which gives the model explicit structure to reason over. It also produces a stable, parseable representation that downstream prompt construction can rely on.

**Overall explanation:** Language models reason over text, so structured rows must be flattened in a way that survives that conversion without losing meaning. Serializing each row into a JSON object keeps the column name attached to its value, which allows the model to distinguish a customer name from a product name even when both are short strings. Converting a Spark row to a dictionary and then to a JSON string is the idiomatic way to do this inside a Fabric notebook and produces one self-describing record per row. Positional formats such as bare delimited strings save tokens but force the model to guess at meaning, which degrades answer quality on wide tables. Preserving field context during serialization is the design principle being tested.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)

*My attempt:* Correct.

#### 176. Udemy Set 4, Q15

**Question**

A multinational retailer analyses product reviews written in English, Spanish, Japanese, and Arabic. For each review the pipeline must produce a sentiment score and several extracted attributes such as defect type and urgency, and downstream systems require the output to be valid JSON on every call. The team is choosing how to deploy and call an Azure OpenAI model from Fabric notebooks. Which configuration best satisfies the requirements?

**Correct answer:** Deploy a current multilingual chat completion model and call it with a system message that defines the required fields, using the response format setting that constrains output to JSON.

**Explanation (correct option):** A current chat model handles all four languages without a separate translation stage, which keeps the pipeline simple. Constraining the response format guarantees parseable JSON rather than relying on the model to follow a formatting instruction.

**Overall explanation:** Two requirements drive this choice: the content spans several languages, and the consumer is a machine rather than a person. Current chat completion models are trained across many languages, so a single deployment can read all four scripts and reason over them without an upstream translation step. The output requirement is met by the response format setting rather than by prompt wording, because that setting causes the service itself to constrain generation to syntactically valid JSON. The system message still matters, since it defines which fields must appear and what values they may take, but it no longer has to police syntax. Separating the model capability decision from the output enforcement mechanism is what this question assesses.

*Domain (Udemy):* Design and implement retrieval-augmented generation (RAG)

*My attempt:* Correct.

#### Starttest Q38 (starttest.com, ITD version)

**Question**

You have an enterprise procurement application named App1. App1 stores purchase requests, approval limits, supplier contracts, and inventory reservations in Azure SQL Database. App1 uses an LLM to draft messages from a static procurement policy guide. You need to identify the assistant feature that requires structured query results from Azure SQL Database. Which feature should you select?

**Options**

- A. Summarize the procurement policy guide into section headings, a summary, and action items.
- B. Classify a supplier email by comparing the message text with predefined categories and examples.
- C. Check a purchase request against current approval, contract, and inventory data before drafting a recommendation.
- D. Rewrite a purchase request justification to match a formal tone, reading level, and word limit.

**Correct answer:** C

**Rationale (shown on screen):** The correct feature is checking a purchase request against current approval, contract, and inventory data because the assistant must retrieve current structured records from Azure SQL Database before generating a recommendation. Rewriting text, summarizing a static guide, and classifying an email can be performed from supplied text, instructions, or examples without retrieving current relational data.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 3.3 Design and implement RAG.

#### Starttest Q39 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that stores product support articles. An application retrieves the five closest article passages for each customer question. Each passage includes Url and Text. Generated answers sometimes include product limits that are not present in the retrieved passages. You need to assemble the next LLM request. The solution must meet the following requirements: use the retrieved passage text as grounding data; constrain answers to the retrieved passages; include inline citations that reference passage URLs. Which prompt assembly should you use?

**Options**

- A. System message: include retrieved passages. User message: request an answer from model knowledge and include citation instructions.
- B. System message: use a support-agent tone. User message: include conversation history, the question, and citation instructions.
- C. System message: answer only from provided context. User message: include passage IDs, the question, and citation instructions.
- D. System message: answer only from provided context. User message: include delimited passage text, URLs, the question, and citation instructions.

**Correct answer:** D

**Rationale (shown on screen):** The correct prompt assembly provides the retrieved passage text and URLs, asks the model to answer only from that context, and gives citation instructions that can be satisfied from the provided URLs. Passage IDs alone do not provide grounding text, tone and history do not address unsupported facts, and requesting an answer from model knowledge conflicts with the grounding requirement.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 3.3 Design and implement RAG.

#### Starttest Q41 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a stored procedure named dbo.Procedure1. The procedure inserts AI-generated values into the Category, Priority, and RouteQueue columns of dbo.Table1. A prototype uses an embeddings external model and AI_GENERATE_EMBEDDINGS for similarity search over ticket text. You need to move the AI call into T-SQL and produce values that dbo.Procedure1 can parse into the three target columns. Which implementation should you use?

**Options**

- A. Call the embeddings external model by using AI_GENERATE_EMBEDDINGS and parse the vector in T-SQL.
- B. Invoke a chat endpoint by using sp_invoke_external_rest_endpoint and parse the JSON response in T-SQL.
- C. Create one embeddings external model for each target column and call each model from T-SQL.
- D. Alter the embeddings external model by setting PARAMETERS to the target column names.

**Correct answer:** B

**Rationale (shown on screen):** The correct implementation calls a chat endpoint by using sp_invoke_external_rest_endpoint and parses the JSON response because the procedure needs discrete, schema-aligned values for database columns. AI_GENERATE_EMBEDDINGS returns vectors for similarity search, not categorical values. Setting PARAMETERS on an embeddings model does not convert vector output into structured values, and creating multiple embeddings models still produces embeddings rather than parseable column values.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 3.1 Design and implement models and embeddings.

#### Starttest Q43 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains a table named dbo.RagResponse. The table includes an AnswerText column of type nvarchar(max). A stored procedure calls an Azure OpenAI chat completions endpoint by using sp_invoke_external_rest_endpoint. The procedure stores the returned JSON payload in @response. You need to save the generated answer from the first chat choice. The solution must meet the following requirements: preserve answers longer than 4,000 characters; store only the assistant message content. How should you complete the statement? Select the appropriate options in the answer area.

**Answer area (completed statement, selections inferred)**

DECLARE @answer nvarchar(max);
SELECT @answer = GeneratedAnswer FROM [dropdown not captured] (@response, '$.result.choices[0]') WITH (GeneratedAnswer nvarchar(max) [dropdown not captured]);
INSERT dbo.RagResponse(RequestId, AnswerText) VALUES (@requestId, @answer);

**Correct answers (from rationale):** OPENJSON in the FROM clause, and '$.message.content' as the WITH path.

**Rationale (shown on screen):** The correct completion uses OPENJSON with a WITH clause that returns nvarchar(max), which preserves long assistant responses, and extracts the generated text from $.message.content. JSON_VALUE returns nvarchar(4000), JSON_QUERY returns objects or arrays rather than scalar answer text, and JSON_MODIFY changes JSON instead of extracting the assistant message content from the chat choice.

Verify this: the dropdown selections were not visible in the captured images, so both answers are taken from the rationale. Objective: 3.3 Design and implement RAG.

#### Starttest Q44 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1. A stored procedure has the following variables: @question stores the user question; @contextJson stores retrieved product context; @response stores the JSON returned from an Azure OpenAI chat deployment. The procedure calls the deployment by using sp_invoke_external_rest_endpoint. You need to generate a grounded answer. The solution must meet the following requirements: restrict answers to the retrieved context; send both @question and @contextJson; return only the assistant message content. Which implementation should you use?

**Options**

- A. Use a system message and a user message that contains @question and @contextJson; extract $.result.choices[0].message.content.
- B. Use a system message and a user message that contains @question and @contextJson; extract $.choices[0].message.content.
- C. Use one user message that contains @question and @contextJson; extract $.result.choices[0].message.content.
- D. Use a system message and a user message that contains only @question; extract $.result.choices[0].message.content.

**Correct answer:** A

**Rationale (shown on screen):** The correct implementation uses a system message for fixed grounding instructions, a user message that includes both the retrieved context and question, sp_invoke_external_rest_endpoint for the T-SQL HTTP call, and the response path that accounts for the SQL wrapper around the endpoint response. Omitting the system message weakens the fixed instruction, omitting the retrieved context prevents grounded generation, and using $.choices[0].message.content does not match the wrapped response shape.

Screen result: B, C and D marked incorrect; A marked correct. Objective: 3.3 Design and implement RAG.

#### Starttest Q48 (starttest.com, ITD version)

**Question**

You have an Azure SQL stored procedure for a support assistant. The procedure stores the user question in @question and the top five retrieved product rows in @contextJson. The LLM endpoint accepts a JSON request body that contains one prompt property. You need to build the prompt payload. The solution must meet the following requirements: ground the answer in retrieved product rows; include the user question; instruct the model to avoid answers not supported by the context. Which payload should you use?

**Options**

- A. A prompt that includes @question and @contextJson only.
- B. A prompt that includes general product-answering instructions and @question.
- C. A prompt that includes grounding instructions, @question, and @contextJson.
- D. A prompt that includes grounding instructions and @question only.

**Correct answer:** A on screen; the rationale describes C. ANSWER KEY CONFLICT.

**Rationale (shown on screen):** The correct payload includes instructions, the user question, and the retrieved context, which are all needed for grounded generation. Instructions and the question without context cannot ground the answer in database results, question and context without explicit grounding instructions are less constrained, and general product-answering instructions allow unsupported model knowledge.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 3.3 Design and implement RAG.
