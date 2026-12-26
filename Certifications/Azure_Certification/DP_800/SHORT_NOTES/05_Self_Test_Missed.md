# DP-800 self-test: the 80 questions you missed

[↑ Tracker](00_Tracker.md) · [Must-know sheet](01_Must_Know_Cram.md)

Answer first, then click **Show answer**. Change `☐` to `☑` when you get it right.
These are the Udemy questions marked wrong in your files. Most options were not captured, so say your answer before opening.
The source is third-party and not verified by Microsoft.

| Topic | Missed |
|---|---|
| [T-SQL querying: JSON, regex, window functions and CTEs](#t-sql-querying-json-regex-window-functions-and-ctes) | 8 |
| [Database projects, CI/CD and deployment](#database-projects-cicd-and-deployment) | 8 |
| [Security: RLS, masking, encryption and permissions](#security-rls-masking-encryption-and-permissions) | 6 |
| [Data API builder (REST and GraphQL)](#data-api-builder-rest-and-graphql) | 5 |
| [Vector data types, vector indexes and vector search](#vector-data-types-vector-indexes-and-vector-search) | 5 |
| [Full-text and hybrid search](#full-text-and-hybrid-search) | 5 |
| [RAG pipeline, prompts and chat calls](#rag-pipeline-prompts-and-chat-calls) | 5 |
| [Triggers, change tracking and CDC](#triggers-change-tracking-and-cdc) | 4 |
| [Schema design, constraints and sequences](#schema-design-constraints-and-sequences) | 3 |
| [Functions, views and table-valued functions](#functions-views-and-table-valued-functions) | 3 |
| [Stored procedures and error handling](#stored-procedures-and-error-handling) | 3 |
| [Copilot and AI-assisted development tools](#copilot-and-ai-assisted-development-tools) | 3 |
| [Entra ID, secrets and endpoint authentication](#entra-id-secrets-and-endpoint-authentication) | 3 |
| [Transactions, isolation and blocking](#transactions-isolation-and-blocking) | 3 |
| [Monitoring and performance analysis](#monitoring-and-performance-analysis) | 3 |
| [Table types: temporal, ledger, memory-optimized, external](#table-types-temporal-ledger-memory-optimized-external) | 2 |
| [Graph tables](#graph-tables) | 2 |
| [Partitioning](#partitioning) | 2 |
| [Source control, branches and pull requests](#source-control-branches-and-pull-requests) | 2 |
| [External models, credentials and model choice](#external-models-credentials-and-model-choice) | 2 |
| [Embedding generation and maintenance](#embedding-generation-and-maintenance) | 2 |
| [Indexes and columnstore](#indexes-and-columnstore) | 1 |

---

## T-SQL querying: JSON, regex, window functions and CTEs

### ☐ 103. Udemy Set 1, Q17

You are a data engineer working in Microsoft Fabric. You have a SQL database in Microsoft Fabric that contains an Orders table with the following structure: OrderID (INT), CustomerID (INT), OrderDate (DATE), OrderDetails (NVARCHAR(MAX)) The OrderDetails column stores JSON data in the following format:{"product": "Laptop", "quantity": 2, "price": 1299.99} You need to write a query that returns one row per order, with a new JSON array column called SummaryArray that combines the CustomerID and the product value extracted from OrderDetails into a JSON array. For example, a row should produce: [101, "Laptop"]. Which T-SQL query correctly produces this result?

<details>
<summary>Show answer</summary>

**Answer:**

```sql
SELECT OrderID, JSON_ARRAY(CustomerID, JSON_VALUE(OrderDetails, '$.product')) AS SummaryArray
FROM Orders;
```

**Why:** JSON_ARRAY() constructs a JSON array from a list of scalar values, making it the right function to combine CustomerID and the extracted product string into a single JSON array like [101, "Laptop"]. JSON_VALUE() correctly extracts the scalar string value from the OrderDetails JSON column using the path expression '$.product'.

**You picked:** SELECT OrderID, OPENJSON(OrderDetails, '$.product') AS SummaryArrayFROM OrdersWHERE CustomerID IS NOT NULL;

</details>

### ☐ 106. Udemy Set 1, Q20

You are a data engineer working in Microsoft Fabric. You need to write a T-SQL query against a SQL database in Microsoft Fabric to retrieve all customers from the Sales.Customers table who have placed at least one order with a total amount greater than 5000 in the Sales.Orders table. The query must use a correlated subquery to check for the existence of qualifying orders for each customer. Which T-SQL query correctly accomplishes this requirement?

<details>
<summary>Show answer</summary>

**Answer:**

```sql
SELECT c.CustomerID, c.CustomerName
FROM Sales.Customers AS c
WHERE EXISTS ( SELECT 1
FROM Sales.Orders AS o
WHERE o.CustomerID = c.CustomerID AND o.TotalAmount > 5000);
```

**Why:** This query uses a correlated subquery with EXISTS, where the inner SELECT references c.CustomerID from the outer query, making it a true correlated subquery. For each row in Sales.Customers, the subquery is evaluated to check whether at least one order exists with TotalAmount &gt; 5000, which precisely matches the stated requirement.

**You picked:** SELECT c.CustomerID, c.CustomerNameFROM Sales.Customers AS cWHERE c.CustomerID IN ( SELECT CustomerID FROM Sales.Orders …

</details>

### ☐ 124. Udemy Set 2, Q13

You are a data engineer working with Microsoft Fabric. You have a SQL database that contains an Orders table with the following columns:

OrderID    INT

CustomerID INT

OrderDate  DATE

Items      NVARCHAR(MAX)

The Items column stores order items as a JSON array, for example:

```sql
[
{"ProductID":101,"Qty":2},
{"ProductID":205,"Qty":1}
]
```

You need to return one row for each item in every order, with OrderID, ProductID, and Qty exposed as separate columns.

Which T-SQL query correctly uses OPENJSON to return the required result?

```sql
SELECT
o.OrderID,
JSON_VALUE(o.Items, '$.ProductID') AS ProductID,
JSON_VALUE(o.Items, '$.Qty') AS Qty
```

<details>
<summary>Show answer</summary>

**Answer** (your file lost the full code; this version is written by me from the explanation):

```sql
SELECT o.OrderID, i.ProductID, i.Qty
FROM dbo.Orders AS o
CROSS APPLY OPENJSON(o.Items)
     WITH (ProductID int '$.ProductID', Qty int '$.Qty') AS i;
```

**Why:** OPENJSON with a WITH clause parses each element of the JSON array stored in Items and maps the ProductID and Qty properties to typed columns. The CROSS APPLY causes one output row to be generated per array element, correctly flattening the array into individual rows for every order item.

</details>

### ☐ 127. Udemy Set 2, Q16

You are designing an Azure SQL Database to store customer order data. The Orders table contains a JSON column named order_details, which includes a status field. Analysts frequently query orders by the status value stored in the JSON, for example:

```sql
SELECT order_id, order_details
FROM dbo.Orders
WHERE JSON_VALUE(order_details, '$.status') = 'Shipped';
```

The table contains millions of rows, and these queries are performing poorly. You need to improve query performance for this filtering pattern while making the fewest possible changes to the existing schema.

What should you do?

<details>
<summary>Show answer</summary>

**Answer:** Add a computed column that extracts the status value using JSON_VALUE, and create a nonclustered index on that computed column.

**Why:** Adding a computed column that uses JSON_VALUE(order_details, '$.status') and then creating a nonclustered index on that computed column allows the query optimizer to use the index when filtering on the extracted JSON value. This approach improves query performance with minimal schema redesign, as the existing JSON column and application code remain unchanged.

**You picked:** Create a full-text index on the order_details column to enable faster text-based searching within the JSON string.

</details>

### ☐ 136. Udemy Set 2, Q25

A data engineer at a retail company is building a customer deduplication pipeline in Microsoft Fabric using a Warehouse. The source table dbo.customers contains customer names that were entered manually and may include typos or slight variations. The engineer needs to identify pairs of customer records where the names are very similar but not identical, using a threshold that returns only highly similar matches. Specifically, they want to use a function that returns a value between 0 and 100, where 100 represents an exact match, and they want to return only pairs with a similarity score of 85 or above. Which T-SQL query correctly accomplishes this goal?

<details>
<summary>Show answer</summary>

**Answer:**

```sql
SELECT a.customer_id, b.customer_id, EDIT_DISTANCE_SIMILARITY(a.customer_name, b.customer_name) AS similarity_score
FROM dbo.customers aJOIN dbo.customers b ON a.customer_id < b.customer_id
WHERE EDIT_DISTANCE_SIMILARITY(a.customer_name, b.customer_name) >= 85;
```

**Why:** EDIT_DISTANCE_SIMILARITY returns an integer between 0 and 100, where 100 indicates an exact match and higher values represent greater similarity. Using &gt;= 85 correctly filters for highly similar name pairs, and a.customer_id &lt; b.customer_id ensures each pair is returned only once without self-joins.

**You picked:** SELECT a.customer_id, b.customer_id, EDIT_DISTANCE_SIMILARITY(a.customer_name, b.customer_name) AS similarity_scoreFROM …

</details>

### ☐ 173. Udemy Set 4, Q12

A table named customer_data has a phone_number column holding values in mixed formats such as parenthesized area codes, hyphenated groups, digits only, and values prefixed with a country code. You need to return only the rows whose value matches a ten digit North American pattern, permitting an optional leading country code, optional parentheses around the area code, and hyphens or spaces as separators. Which approach should you use?

<details>
<summary>Show answer</summary>

**Answer:** Filter with REGEXP_LIKE, passing the column and a pattern anchored at both ends that makes the country code and the separators optional.

**Why:** REGEXP_LIKE evaluates a pattern as a boolean predicate, which is exactly what a WHERE clause needs. Anchoring the pattern at the start and end prevents partial matches inside longer strings.

**You picked:** Filter with PATINDEX using the same regular expression.

</details>

### ☐ 183. Udemy Set 4, Q22

A table named customer_contacts contains a phone_number column in inconsistent formats. The rows have already been validated, and you now need to produce a normalized output column named clean_phone that contains only the ten digits, together with a separate column holding just the three digit area code extracted from each value. Which combination of functions should you use?

<details>
<summary>Show answer</summary>

**Answer:** Use REGEXP_REPLACE with a negated digit character class to remove every non-numeric character, and REGEXP_SUBSTR to return the first three digit group.

**Why:** Replacing everything that is not a digit collapses any of the input formats to the bare digits needed for clean_phone. REGEXP_SUBSTR returns the matched text itself, which is what extracting the area code requires.

**You picked:** Use REGEXP_LIKE to strip the separators and REGEXP_COUNT to return the area code.

</details>

### ☐ 184. Udemy Set 4, Q23

Using a SQL database in Microsoft Fabric, you must first aggregate a sales table into one row per region and month, then add a column showing the rank of each month within its region by total sales, with tied months receiving the same rank and no gaps in the numbering. Which approach produces this result?

<details>
<summary>Show answer</summary>

**Answer:** Aggregate in a common table expression, then apply DENSE_RANK partitioned by region and ordered by the monthly total in descending order.

**Why:** Aggregating first is necessary because the ranking must operate on monthly totals rather than individual sales rows. DENSE_RANK assigns equal values to ties and continues numbering without skipping, which matches the stated requirement exactly.

**You picked:** Aggregate in a common table expression, then apply NTILE with four buckets partitioned by region.

</details>

---

## Database projects, CI/CD and deployment

### ☐ 87. Udemy Set 1, Q1

A data engineering team maintains a SQL Database Project in Azure DevOps for their SQL database in Microsoft Fabric. A developer has added a new column CustomerSegment NVARCHAR(50) NOT NULL to the dbo.Customers table in the project's .sql schema file. The team uses a CI/CD pipeline with the sqlpackage command-line tool to deploy changes. During the deployment to the production database, the pipeline fails with an error indicating a data loss risk because the existing table contains rows and the new column has no default value. Which change should the developer make to resolve this deployment failure while following recommended practices for SQL Database Projects?

<details>
<summary>Show answer</summary>

**Answer:** Change the column definition in the .sql schema file to CustomerSegment NVARCHAR(50) NOT NULL DEFAULT ('Unassigned') and add a post-deployment script to update existing rows if needed.

**Why:** Adding a DEFAULT constraint to the column definition allows the sqlpackage command-line tool to add the new NOT NULL column to an existing table that already contains rows, because SQL Server will use the default value to populate the new column for all existing records. This approach follows recommended SQL Database Project practices by keeping the schema definition accurate in the .sql file while using a post-deployment script to handle any custom data migration logic.

**You picked:** Change the column definition in the .sql schema file to CustomerSegment NVARCHAR(50) NULL and add a pre-deployment …

</details>

### ☐ 92. Udemy Set 1, Q6

You are a data engineer at a financial services company. Your team is migrating database development workflows to use SQL Database Projects in Microsoft Fabric. A junior developer has created a new SDK-style SQL Database Project and added several table definitions. Before publishing to the Fabric workspace, the developer needs to validate that the project compiles without errors and produces the correct deployment artifact. Which command should the developer run from the project directory to build the SDK-style SQL Database Project and generate the deployment artifact?

<details>
<summary>Show answer</summary>

**Answer:** dotnet build

**Why:** SDK-style SQL Database Projects leverage the .NET SDK build system, so dotnet build is the correct command to compile the project, validate the SQL object definitions, and generate the .dacpac deployment artifact in the bin/Debug or bin/Release output folder. This is the standard build command for SDK-style projects and aligns with modern .NET tooling used in CI/CD pipelines.

**You picked:** msbuild /t:Deploy /p:TargetDatabaseName=MyDatabase

</details>

### ☐ 102. Udemy Set 1, Q16

A data engineering team is building a CI/CD pipeline for a SQL Database Project in Azure DevOps. The project contains stored procedures, views, and table definitions. The team wants to implement a testing strategy that validates individual stored procedures in isolation, using mock data and without deploying to a shared environment. They also want to ensure that after a full deployment to a staging environment, the integrated components work together correctly before promoting to production. Which combination of testing approaches should the team implement to meet both requirements?

<details>
<summary>Show answer</summary>

**Answer:** Use tSQLt unit tests executed during the build stage against a LocalDB or containerized SQL instance to test stored procedures in isolation, and use post-deployment integration tests executed against the staging environment to validate end-to-end data flows.

**Why:** A dedicated unit testing framework supports fake tables and mock objects, which isolates a single procedure from shared state during the build stage. Running integration tests afterwards against a deployed staging environment then validates that the objects work together, which satisfies both stated requirements.

**You picked:** Use Azure Logic Apps runs as unit tests against the development environment to test stored procedures in isolation, and …

</details>

### ☐ 112. Udemy Set 2, Q1

A data engineering team maintains a SQL Database Project in Azure DevOps to manage schema changes for a Microsoft Fabric SQL database. A developer has added a new table called SalesMetrics to the project and modified an existing stored procedure. The team uses a CI/CD pipeline to deploy changes. After committing the changes to the main branch, the pipeline runs successfully, but the developer notices that the SalesMetrics table does not exist in the target database after deployment. Which action should the developer take to resolve this issue?

<details>
<summary>Show answer</summary>

**Answer:** Verify that the .sql file defining the SalesMetrics table is included in the SQL Database Project (.sqlproj) file and that the build output includes the table definition before redeploying.

**Why:** If a new .sql file is created in the project folder but not properly included in the .sqlproj file, the build will not compile that object, and the DACPAC will not contain the table definition. Verifying that the file is referenced in the project and that the DACPAC build output includes SalesMetrics directly addresses the root cause of the missing table after a successful pipeline run.

**You picked:** Add a post-deployment script to the SQL Database Project that explicitly runs a CREATE TABLE statement for SalesMetrics …

</details>

### ☐ 121. Udemy Set 2, Q10

You are a data engineer at a financial services company. Your team is migrating database development workflows to use SQL Database Projects in Visual Studio Code with the SQL Database Projects extension. You need to create a new SQL Database Project that supports modern .NET SDK-style project files, allows cross-platform builds without requiring a full SQL Server installation, and integrates with your Azure DevOps CI/CD pipeline. When you initialize the project, which project file format should you select to meet these requirements?

<details>
<summary>Show answer</summary>

**Answer:** An SDK-style .sqlproj file that references the Microsoft.Build.Sql SDK in the project header, enabling NuGet-based dependency management and cross-platform MSBuild support.

**Why:** The SDK-style .sqlproj file references the Microsoft.Build.Sql SDK in the project header (e.g., &lt;Project Sdk="Microsoft.Build.Sql/x.x.x"&gt;), which enables NuGet-based package management, cross-platform MSBuild builds, and seamless integration with Azure DevOps pipelines without requiring a local SQL Server or Visual Studio installation. This is the recommended modern format for SQL Database Projects and is explicitly supported in both Visual Studio Code with the SQL Database Projects extension and VS Code.

**You picked:** A legacy-style .sqlproj file that references Microsoft.Data.Tools.Schema.Sql targets from a locally installed SQL …

</details>

### ☐ 123. Udemy Set 2, Q12

A data engineering team uses a SQL Database Project in Azure DevOps to manage schema changes for their Azure SQL Database. A junior engineer recently connected directly to the production database and added a new index and modified a stored procedure without updating the SQL Database Project source files. The team lead wants to identify these out-of-band changes before the next CI/CD pipeline deployment overwrites them. Which sqlpackage action should the team lead run against the production database to specifically identify changes made directly to the database that are not reflected in the SQL Database Project?

<details>
<summary>Show answer</summary>

**Answer:** Run sqlpackage /Action:DriftReport targeting the production database to generate an XML report that lists schema objects modified directly in the database since the last deployment, without making any changes to the database.

**Why:** sqlpackage /Action:DriftReport is specifically designed to detect schema drift — it compares the registered schema baseline (from the last deployment) against the current state of the target database and produces an XML report of changes made directly to the database outside of the deployment pipeline. It does not alter the database and is the purpose-built tool for this exact scenario.

**You picked:** Run sqlpackage /Action:Extract targeting the production database to create a DACPAC file, then manually diff the …

</details>

### ☐ 149. Udemy Set 3, Q13

A SQL Database Project for a Microsoft Fabric SQL database is already committed to Azure Repos and reviewed through pull requests. The team now wants a continuous integration pipeline that verifies every pull request compiles and that publishes a versioned artifact which the release stage can later deploy without rebuilding. Which pipeline configuration meets these goals?

<details>
<summary>Show answer</summary>

**Answer:** Build the project so that it produces a data-tier application package, then publish that package as a pipeline artifact for the release stage to consume.

**Why:** Building the project compiles every object script and fails the run if references or syntax are invalid, which is the verification the team wants. Publishing the resulting package as an artifact lets the deployment stage apply exactly the version that was validated.

**You picked:** Trigger the pipeline only on a schedule and deploy directly from the source folder.

</details>

### ☐ 177. Udemy Set 4, Q16

The same team now needs a control on the deployment side: after the continuous integration build produces a validated artifact, the stage that deploys to the production database must not execute until a named release manager approves it, and the identity used for that deployment must be scoped to production only. Which Azure DevOps configuration should be used?

<details>
<summary>Show answer</summary>

**Answer:** Define a pipeline environment representing production, add an approval check naming the release manager, and target the deployment job at that environment using a service connection scoped to production.

**Why:** Approval checks are evaluated when a job targets the environment, so the run pauses until the named approver responds. Scoping the service connection to production keeps the deployment credentials separate from those used by lower environments.

**You picked:** Insert a manual script step in the pipeline that waits for a keypress on the agent.

</details>

---

## Security: RLS, masking, encryption and permissions

### ☐ 129. Udemy Set 2, Q18

Regional sales managers query a Sales table in Azure SQL Database through a shared application, and each manager must see only the rows for their own region. The restriction must be enforced by the database rather than by the application, and existing queries must not be rewritten. Which approach should be implemented?

<details>
<summary>Show answer</summary>

**Answer:** Create an inline table-valued function that evaluates the caller's identity against the region column, and bind it to the table with a security policy as a filter predicate.

**Why:** A filter predicate is applied by the engine to every query against the table, so the restriction cannot be bypassed by querying the table directly. Because it is transparent, existing queries continue to run unchanged and simply return fewer rows.

**You picked:** Add a WHERE clause on the region column in every application query.

</details>

### ☐ 161. Udemy Set 3, Q25

A financial services company has already protected a CreditCardNumber column in Azure SQL Database with Always Encrypted using randomized encryption, with the column master key held in Azure Key Vault. A new reporting requirement asks analysts to run range predicates and pattern searches against a separate EncryptedAnnualIncome column without the database engine or its administrators ever gaining access to plaintext outside a protected boundary. Which approach allows these richer predicates while preserving the protection guarantee?

<details>
<summary>Show answer</summary>

**Answer:** Configure Always Encrypted with secure enclaves and enable the enclave-capable key so that range and pattern predicates are evaluated inside the protected enclave.

**Why:** Secure enclaves create an isolated region of memory that the database engine itself cannot inspect, where the driver can delegate operations on encrypted data. This permits comparison and pattern matching over randomized-encrypted columns while plaintext never becomes visible to administrators.

**You picked:** Decrypt the column into a temporary table before running the reporting queries.

</details>

### ☐ 163. Udemy Set 4, Q2

After a masking rule is applied to a PhoneNumber column, most analysts see masked values as expected, but one analyst who was recently granted SELECT permission still sees complete unmasked numbers. The rule itself is confirmed to be present on the column and no queries have been changed. What is the most likely cause and the appropriate remediation?

<details>
<summary>Show answer</summary>

**Answer:** The analyst is a member of a role holding the UNMASK permission, so that permission should be revoked from the principal or the role.

**Why:** The UNMASK permission causes masking rules to be bypassed for that principal, which produces exactly this symptom. Removing it from the analyst or from the role that carries it restores the masked output.

**You picked:** The analyst's client tool caches results, so the cache should be cleared.

</details>

### ☐ 174. Udemy Set 4, Q13

A table named TransactionData must remain fully queryable by the ReportingGroup for analysis, except that two columns holding a national identifier and an account number must never be returned to that group. All other columns must stay available, and existing queries that select the permitted columns must continue to work. Which approach should be used?

<details>
<summary>Show answer</summary>

**Answer:** Apply column-level security by denying SELECT on the two sensitive columns to the ReportingGroup while leaving table-level SELECT in place.

**Why:** Column-level permissions restrict individual columns while the rest of the table remains readable, which matches the requirement precisely. Queries that select only permitted columns continue to succeed, and those that reference a restricted column are rejected.

**You picked:** Create a view that omits the two columns and rely on the group querying the view instead of the table.

</details>

### ☐ 179. Udemy Set 4, Q18

A SQL database in Microsoft Fabric contains several tables, one of which holds sensitive customer financial records. Only members of the FinanceAnalysts security group may query that table, while all other workspace members must retain access to the remaining tables. The solution must not change database-wide roles and must not create an additional database. What should the data engineer do?

<details>
<summary>Show answer</summary>

**Answer:** Grant SELECT on the sensitive table to the FinanceAnalysts group and deny SELECT on that table to the other principals, leaving permissions on the remaining tables unchanged.

**Why:** Object-level permissions are granted and denied per securable, so SELECT can be controlled on a single table without altering database-level roles or moving data. A DENY overrides any GRANT inherited from a broader role membership, which makes the restriction reliable even when wider read access exists elsewhere in the database.

**You picked:** Move the sensitive table to a separate database and grant the group access there.

</details>

### ☐ 182. Udemy Set 4, Q21

A healthcare organization stores a PhoneNumber column in a format such as 555-867-5309. Compliance requires that analysts see only the final four digits, with the preceding characters replaced so a value renders as XXX-XXX-5309. The data engineer alters the column to add a mask using the partial function with a prefix length of zero, the padding string XXX-XXX-, and a suffix length of four. What will an analyst who has SELECT permission but no additional privileges see?

<details>
<summary>Show answer</summary>

**Answer:** XXX-XXX-5309, because no leading characters are exposed, the supplied padding is inserted, and the final four characters are revealed.

**Why:** The first argument controls how many leading characters remain visible, and zero means none are exposed. The padding string is then emitted literally and the last four characters of the stored value follow it.

**You picked:** XXXXXXXXXXXX, because the partial function replaces every character with the padding character.

</details>

---

## Data API builder (REST and GraphQL)

### ☐ 108. Udemy Set 1, Q22

A data engineer is working with Azure SQL Database and needs to expose specific tables to a modern web application. The development team requires an endpoint that allows client applications to request exactly the fields they need, combine data from multiple tables in a single network call, and avoid the over-fetching and under-fetching problems common with traditional REST APIs. The engineer decides to use Azure API Management (APIM) to publish this endpoint. Which resolver approach should the engineer configure in Azure API Management to meet these requirements?

<details>
<summary>Show answer</summary>

**Answer:** Configure a synthetic GraphQL API in Azure API Management by importing the Azure SQL Database schema, then define resolvers that map GraphQL query fields to SQL queries executed against the database.

**Why:** Azure API Management supports creating synthetic GraphQL APIs where the engineer defines a GraphQL schema and configures resolvers that translate each GraphQL field or query into backend calls—such as SQL queries against Azure SQL Database. This approach directly addresses the requirement to let clients specify exactly which fields they need and retrieve data from multiple tables in a single request, eliminating over-fetching and under-fetching.

**You picked:** Configure a SOAP passthrough API in Azure API Management that wraps the Azure SQL Database stored procedures and …

</details>

### ☐ 115. Udemy Set 2, Q4

A Data API builder configuration exposes a Products entity over REST. Client developers report that they must download the whole collection and filter it in the browser, because the endpoint accepts no way to restrict rows by category or to sort by price. Which change to the entity configuration addresses this?

<details>
<summary>Show answer</summary>

**Answer:** Enable the filtering and sorting capabilities for the entity so that consumers can supply filter and ordering parameters on the request.

**Why:** These capabilities let a caller express a predicate and an ordering as query string parameters, which the runtime translates into a database query. Filtering therefore happens in the database rather than in the browser.

**You picked:** Add a GraphQL surface to the entity and leave the REST surface unchanged.

</details>

### ☐ 167. Udemy Set 4, Q6

A Data API builder configuration already exposes Product and Category entities over GraphQL. Client developers report that a Product query cannot navigate to its related Category, so they must issue a second request and join the results themselves. The underlying tables are related by a foreign key. What should be added to the configuration to enable navigation from Product to Category in a single GraphQL query?

<details>
<summary>Show answer</summary>

**Answer:** Add a relationships section to the Product entity that names the target entity, states the cardinality, and identifies the linking fields.

**Why:** Relationships must be declared explicitly so the runtime can expose a navigation field on the Product type. Declaring the cardinality and the source and target fields tells the runtime how to resolve the nested selection into a join.

**You picked:** Define a stored procedure entity that returns products and their categories.

</details>

### ☐ 170. Udemy Set 4, Q9

A team is deploying Data API builder alongside a web application and must supply the database connection details. The configuration file is committed to source control and is used for local development as well as production. The team wants to avoid storing any credential at all and to follow least privilege. Which approach should they use?

<details>
<summary>Show answer</summary>

**Answer:** Reference an environment variable from the configuration file, and set that variable in each environment to a connection string that authenticates with a managed identity granted only the required database roles.

**Why:** Referencing an environment variable keeps the value out of the committed file and lets each environment supply its own. Authenticating with a managed identity removes the password entirely, and restricting the identity to the roles it needs enforces least privilege.

**You picked:** Generate a shared access signature and place it in the configuration file.

</details>

### ☐ 171. Udemy Set 4, Q10

You are configuring Data API builder to expose a dbo.SalesOrders table. The REST endpoint must be reachable at the path /orders and must accept only GET and POST requests. Which entity definition is correct?

<details>
<summary>Show answer</summary>

**Answer:** An entity whose source is dbo.SalesOrders, with a rest object that enables the endpoint, sets path to /orders, and lists get and post in its methods array, followed by a permissions array.

**Why:** The rest object carries the endpoint settings for the entity, where path overrides the default name-based route and the methods array restricts which verbs are accepted. The permissions array is still required because Data API builder denies access to an entity that defines no roles or actions.

**You picked:** An entity whose source is dbo.SalesOrders with a top-level path property of /orders and no rest object.

</details>

---

## Vector data types, vector indexes and vector search

### ☐ 97. Udemy Set 1, Q11

A data engineer at a retail company is designing a semantic search solution using Microsoft Fabric. The solution will store product embeddings generated by Azure OpenAI Service, where each embedding vector has 1,536 dimensions. The engineer needs to create a table in a SQL database in Microsoft Fabric to store these vectors and enable efficient similarity searches. Which approach correctly defines the vector column and an appropriate index to support this requirement?

<details>
<summary>Show answer</summary>

**Answer:** Define the column using the VECTOR(1536) data type and create a vector index using CREATE VECTOR INDEX with the DISKANN index type on the column.

**Why:** Microsoft Fabric's SQL database in Microsoft Fabric and SQL database support the native VECTOR(n) data type, where n specifies the number of dimensions (up to 1,998), making VECTOR(1536) the appropriate declaration for text-embedding-3-large or similar 1,536-dimension embeddings from Azure OpenAI Service. The DISKANN (Disk-based Approximate Nearest Neighbor) algorithm is the supported vector index type in Microsoft Fabric for performing efficient approximate nearest neighbor (ANN) similarity searches at scale.

**You picked:** Define the column using the VARBINARY(MAX) data type to store serialized float arrays and create a full-text index on …

</details>

### ☐ 139. Udemy Set 3, Q3

A team is choosing an embedding model for a semantic search feature in Azure SQL Database. One candidate produces 3,072-dimension vectors and another produces 1,536-dimension vectors with only marginally lower measured relevance on the team's labelled query set. The table will hold roughly forty million rows. Which consideration should drive the decision, and what follows from it?

<details>
<summary>Show answer</summary>

**Answer:** Choose the smaller model, because vector storage and index size scale with dimension count multiplied by row count, and the measured quality difference does not justify doubling that cost.

**Why:** Each additional dimension is stored for every row, so doubling dimensionality roughly doubles the space the column and its index consume across forty million rows. When the labelled evaluation shows only a marginal quality difference, the smaller vector is the better engineering trade.

**You picked:** Choose the larger model and store the vectors as text to save space.

</details>

### ☐ 157. Udemy Set 3, Q21

Before rolling out a new embedding model, a data engineering team wants to measure how much ranking quality their production approximate vector search in Azure AI Search is losing. They plan to build a small evaluation index containing roughly 20,000 document chunks and to compute the exact set of true nearest neighbours for a fixed list of test queries, so that production results can be compared against it. Which vector search configuration should they use for the evaluation index?

<details>
<summary>Show answer</summary>

**Answer:** Exhaustive k-nearest neighbour search, which compares the query vector against every vector in the index.

**Why:** Exhaustive search returns the true nearest neighbours by definition, which is exactly what a recall baseline requires. At twenty thousand vectors the linear scan cost is acceptable because the index is used for measurement rather than production traffic.

**You picked:** Hierarchical Navigable Small World with a high number of candidate connections.

</details>

### ☐ 165. Udemy Set 4, Q4

A team retrieving document chunks from a SQL database in Microsoft Fabric observes that results are poor for some queries. Investigation shows the retrieval code computes Euclidean distance, while the embedding model in use was trained so that semantic similarity is expressed by the angle between vectors rather than their magnitude, and the stored vectors have not been normalized. What should the team change so that retrieval ranks candidates correctly?

<details>
<summary>Show answer</summary>

**Answer:** Compute cosine distance instead, or normalize the vectors to unit length before applying a magnitude-sensitive measure.

**Why:** Cosine distance compares direction and is unaffected by vector magnitude, which is what the model's training assumes. Normalizing to unit length makes Euclidean distance rank identically to cosine, so either change restores correct ordering.

**You picked:** Increase the number of chunks retrieved so that relevant results are more likely to appear.

</details>

### ☐ 169. Udemy Set 4, Q8

A table in a SQL database in Microsoft Fabric stores document chunks together with their embedding vectors. When a clinician submits a question, a notebook generates an embedding for that question and must return the five most semantically similar chunks. The team wants the similarity computation to run inside Fabric without exporting data to an external search service. Which approach should the team use?

<details>
<summary>Show answer</summary>

**Answer:** Use the built-in vector distance function available in Fabric to compute the distance between the query embedding and each stored vector, order by that distance, and limit the result to five rows.

**Why:** A built-in distance function evaluates similarity inside the engine, so no data leaves the database. Ordering by the computed distance and limiting the result yields the nearest chunks in one operation.

**You picked:** Sort the table by the chunk creation timestamp and return the five most recent rows.

</details>

---

## Full-text and hybrid search

### ☐ 120. Udemy Set 2, Q9

A retailer stores product descriptions and their embeddings in Azure SQL Database. Users search with natural language phrases that often share no words with the description text, but they also search by exact model codes that must match precisely. The team wants one search experience that handles both. Which search approach should be implemented?

<details>
<summary>Show answer</summary>

**Answer:** Hybrid search that combines a full-text ranking over the description with a vector distance ranking over the embeddings.

**Why:** The lexical component handles exact tokens such as model codes, where embeddings perform poorly. The vector component handles paraphrased and conceptual phrasing, so combining the two rankings covers both query styles in one experience.

**You picked:** A LIKE predicate with leading and trailing wildcards over the description column.

</details>

### ☐ 122. Udemy Set 2, Q11

A team has implemented hybrid search in Azure SQL Database and wants to know whether adding the vector component actually improved result quality over the previous full-text-only implementation. They have assembled a set of representative queries with human-labelled relevance judgements. Which evaluation approach should they use?

<details>
<summary>Show answer</summary>

**Answer:** Compute a rank-aware relevance metric such as normalized discounted cumulative gain for both configurations over the labelled query set and compare the scores.

**Why:** A rank-aware metric rewards placing highly relevant results near the top, which is what users actually experience. Running it against the same labelled queries for both configurations isolates the effect of the change.

**You picked:** Inspect the raw distance values produced by the vector component.

</details>

### ☐ 133. Udemy Set 2, Q22

A data engineer at a retail company is building a product catalog search solution using Microsoft Fabric. The catalog contains millions of product descriptions stored in a SQL database in Microsoft Fabric, and a full-text index has been created on the description column. Users search for specific words and phrases such as "waterproof hiking boot", and the engineer must return matching products ordered from most to least relevant, using the relevance score produced by full-text search. Which T-SQL construct should the engineer use?

<details>
<summary>Show answer</summary>

**Answer:** Use the CONTAINSTABLE function to return a rowset with KEY and RANK columns, JOIN that rowset back to the product table on the full-text key, and ORDER BY RANK descending.

**Why:** Microsoft Learn documents CONTAINSTABLE as a table-valued function that returns a row per match with a full-text KEY column and a relevance RANK column, using the same search conditions as the CONTAINS predicate. Joining the rowset back to the base table on the key and ordering by RANK descending produces results sorted from most to least relevant, which is what a word-and-phrase search experience needs.

**You picked:** Use the CONTAINS predicate to filter rows where the product description matches the search terms, and apply ORDER BY on …

</details>

### ☐ 140. Udemy Set 3, Q4

A developer is implementing hybrid search in Azure SQL Database. A full-text query returns rows with a relevance rank, and a vector query returns rows with a distance, and the two scores are on incompatible scales that cannot be added or averaged meaningfully. The developer must merge them into a single ordered list. Which technique should be used?

<details>
<summary>Show answer</summary>

**Answer:** Rank the results of each query independently, then combine them with reciprocal rank fusion so each document is scored from the reciprocal of its position in each list.

**Why:** Fusion uses only the position of a document within each list, so the incompatible raw score scales never need to be reconciled. A document that appears reasonably high in both lists outranks one that appears very high in only one.

**You picked:** Multiply the full-text rank by the vector distance and sort ascending.

</details>

### ☐ 154. Udemy Set 3, Q18

A developer must write a single T-SQL statement in Azure SQL Database that returns the twenty most relevant products for a user query, considering both the wording of the description and the semantic similarity of a supplied query embedding. The table has a full-text index on the description and a vector column holding the embeddings. How should the statement be constructed?

<details>
<summary>Show answer</summary>

**Answer:** Produce a ranked candidate set from the full-text rowset function and a second ranked candidate set from the vector search, then join the two on the key and order by their combined fused score.

**Why:** Generating the two candidate sets independently means neither retrieval path is constrained by the other, so lexical-only and semantic-only matches both survive. Joining on the key and ordering by the fused score then produces one list that reflects both signals.

**You picked:** Run a full-text query first and then compute vector distance only over the rows it returned.

</details>

---

## RAG pipeline, prompts and chat calls

### ☐ 111. Udemy Set 1, Q25

You are a data engineer at a retail company building a retrieval-augmented generation (RAG) solution in Microsoft Fabric. You need to use the sys.sp_invoke_external_rest_endpoint system stored procedure within a SQL database in Microsoft Fabric to send a user question along with retrieved product context to the Azure OpenAI Service chat completions API. The retrieved context has already been stored in a variable @context (nvarchar), and the user question is stored in @question (nvarchar). Which T-SQL code correctly constructs and sends the prompt to the Azure OpenAI Service endpoint?

<details>
<summary>Show answer</summary>

**Answer:**

```sql
DECLARE @payload NVARCHAR(MAX) = JSON_OBJECT( 'messages': JSON_ARRAY( JSON_OBJECT('role': 'system', 'content': 'You are a helpful assistant.'), JSON_OBJECT('role': 'user', 'content': @context + ' ' + @question) ), 'max_tokens': 500);
EXEC sys.sp_invoke_external_rest_endpoint @url = 'https://<your-resource>.openai.azure.com/openai/deployments/<deployment>/chat/completions?api-version=2024-02-01', @method = 'POST', @payload = @payload, @credential = [https://<your-resource>.openai.azure.com], @response = @response OUTPUT;
```

**Why:** This option correctly uses the POST HTTP method required by the Azure OpenAI Service chat completions API, constructs the payload using the messages array format expected by the chat completions endpoint, and includes the @credential parameter referencing a database-scoped credential — which is required by sp_invoke_external_rest_endpoint to authenticate securely to external endpoints.

**You picked:** DECLARE @payload NVARCHAR(MAX) = JSON_OBJECT( 'messages': JSON_ARRAY( JSON_OBJECT('role': 'system', 'content': 'You are …

</details>

### ☐ 119. Udemy Set 2, Q8

A data engineer at a financial services company is building a RAG solution using Microsoft Fabric. The solution retrieves relevant document chunks with a vector search over an embedding column and must pass them to Azure OpenAI Service to generate a response. The engineer needs to construct the prompt payload that will be sent to the Azure OpenAI Service chat completions endpoint. Which approach should the engineer use to correctly incorporate the retrieved chunks into the language model request?

<details>
<summary>Show answer</summary>

**Answer:** Combine the retrieved document chunks and the user's question into a structured messages array, placing the chunks as context within the system or user message before invoking the Azure OpenAI Service chat completions endpoint.

**Why:** In a RAG pattern, retrieved document chunks must be injected directly into the prompt payload sent to the language model. By constructing a messages array that includes the retrieved context (typically in the system message or as part of the user message) alongside the user's question, the model can ground its response in the retrieved information when calling the Azure OpenAI Service chat completions endpoint.

**You picked:** Store the retrieved document chunks in a SQL database in Microsoft Fabric table and pass only the table name to the …

</details>

### ☐ 135. Udemy Set 2, Q24

You are building a Retrieval-Augmented Generation (RAG) solution in Microsoft Fabric using Azure OpenAI Service embeddings. Your source data consists of lengthy technical support articles, each averaging 4,000 tokens. You need to design a chunking strategy that maximizes retrieval accuracy while ensuring that each chunk fits within the token limit of the text-embedding-3-large model (8,191 tokens). Users frequently ask questions that require understanding a specific procedure described within a single section of an article. Which chunking strategy should you implement?

<details>
<summary>Show answer</summary>

**Answer:** Split each article into section-based chunks aligned to headings or logical boundaries, with a 10–15% token overlap between adjacent chunks.

**Why:** Section-based chunking aligns chunk boundaries with the logical structure of the document, ensuring that each chunk represents a coherent topic or procedure. Adding a 10–15% token overlap between adjacent chunks preserves context at boundaries, preventing information loss when a procedure spans the end of one section and the beginning of another, which directly improves retrieval precision.

**You picked:** Split each article into individual sentences and embed each sentence independently as a separate chunk.

</details>

### ☐ 145. Udemy Set 3, Q9

A financial services company wants an assistant that answers employee questions about internal compliance policies. The policy documents are revised frequently, answers must cite content the company has approved, and the assistant must not rely on the language model's pre-trained knowledge. Which solution design meets these requirements?

<details>
<summary>Show answer</summary>

**Answer:** Index the approved policy documents in a search service and have the assistant retrieve the most relevant chunks at query time, then pass them to the language model as grounding context.

**Why:** Retrieval at query time means the assistant always reads whatever version is currently indexed, so policy revisions take effect as soon as the index updates. Passing the retrieved text as context also lets the response reference the specific source passages.

**You picked:** Fine-tune a base language model on the current policy documents and redeploy it whenever policies change.

</details>

### ☐ 150. Udemy Set 3, Q14

A financial services company has a working retrieval-augmented generation assistant over its policy library. A second requirement now arrives: the assistant's responses must consistently follow the firm's house style, use a fixed set of internal terminology, and always return answers in a defined section structure. The underlying facts still change weekly and must continue to come from the document library. Which approach should the team take for the new requirement?

<details>
<summary>Show answer</summary>

**Answer:** Fine-tune the model on examples of correctly styled and structured answers while keeping retrieval as the source of factual content.

**Why:** Fine-tuning is effective for teaching consistent form, tone, and vocabulary because those properties are stable rather than volatile. Retrieval continues to supply the changing facts, so the two techniques address different parts of the problem.

**You picked:** Replace retrieval with fine-tuning so that both the style and the policy content live in the model.

</details>

---

## Triggers, change tracking and CDC

### ☐ 143. Udemy Set 3, Q7

A retail company needs to synchronize an Inventory table in Azure SQL Database to a search index once every fifteen minutes. The synchronization job only needs to know which primary keys were inserted, updated, or deleted since its last run so it can re-read those current rows from the base table. Historical values are not required, and the team wants the lightest possible overhead and the smallest storage footprint on the source database. Which technology should be enabled?

<details>
<summary>Show answer</summary>

**Answer:** Change Tracking on the Inventory table.

**Why:** Change Tracking records only the primary keys of changed rows and the operation type, which is precisely what a job that re-reads current rows requires. Its storage footprint and overhead are correspondingly smaller than a full change feed.

**You picked:** Change Data Capture on the Inventory table.

</details>

### ☐ 147. Udemy Set 3, Q11

A retail company needs to propagate row-level insert, update, and delete activity from an Orders table in Azure SQL Database to a downstream real-time pipeline. The pipeline requires the column values both before and after each change, the source applications cannot be modified, and the impact on the transactional workload must remain low. Which technology should be enabled on the database?

<details>
<summary>Show answer</summary>

**Answer:** Change Data Capture on the Orders table, with a downstream reader that queries the generated change tables.

**Why:** Change Data Capture reads the transaction log asynchronously and writes both the old and new versions of each affected row into change tables. Because it works from the log rather than from triggers, it adds little overhead to the writing transactions and requires no application changes.

**You picked:** Temporal tables on the Orders table.

</details>

### ☐ 164. Udemy Set 4, Q3

You manage a dbo.Products table in Azure SQL Database and need every UPDATE to record an audit row in dbo.Products_AuditLog containing the product key, the unit price before the change, the unit price after the change, and the time of the change. The trigger must fire once per statement and must handle statements that modify many rows at once. Which implementation is correct?

<details>
<summary>Show answer</summary>

**Answer:** An AFTER UPDATE trigger that joins the inserted and deleted pseudo-tables on the product key and inserts one audit row per affected row in a single set-based statement.

**Why:** Joining inserted to deleted pairs the new and old version of each modified row, which yields both prices in one pass. A single set-based INSERT correctly handles a multi-row update because the pseudo-tables contain every affected row.

**You picked:** A trigger declared with a FOR EACH ROW clause that references the old and new row values.

</details>

### ☐ 185. Udemy Set 4, Q24

An application writes to a view in Azure SQL Database that joins two base tables. Inserts through the view currently fail because the engine cannot determine how to distribute the supplied columns across both tables. The application cannot be changed to write to the base tables directly. Which object should be created?

<details>
<summary>Show answer</summary>

**Answer:** An INSTEAD OF INSERT trigger on the view that reads the supplied rows and inserts the appropriate columns into each base table.

**Why:** An INSTEAD OF trigger replaces the failing operation with logic the developer controls, so the ambiguity about which table receives which column is resolved explicitly. The application continues to issue an insert against the view unchanged.

**You picked:** An AFTER INSERT trigger on the view that writes the rows to both base tables.

</details>

---

## Schema design, constraints and sequences

### ☐ 105. Udemy Set 1, Q19

You are designing an Azure SQL Database to store sales order data. You need to implement a table called SalesOrderDetail with the following business rules: 
- Each row must be uniquely identified by a combination of OrderID and LineNumber.
- The ProductID column must reference valid products in the Product table.
- The Quantity column must always contain a value greater than zero.
- The DiscountPercent column should automatically store 0 if no value is provided during an INSERT. Which Transact-SQL statement correctly implements all four business rules?

<details>
<summary>Show answer</summary>

**Answer:**

```sql
CREATE TABLE SalesOrderDetail ( OrderID INT NOT NULL, LineNumber INT NOT NULL, ProductID INT NOT NULL, Quantity INT NOT NULL, DiscountPercent DECIMAL(5,2) NOT NULL DEFAULT 0,
CONSTRAINT PK_SalesOrderDetail PRIMARY KEY (OrderID, LineNumber),
CONSTRAINT FK_SalesOrderDetail_Product FOREIGN KEY (ProductID) REFERENCES Product(ProductID),
CONSTRAINT CHK_Quantity CHECK (Quantity > 0));
```

**Why:** This statement defines a composite PRIMARY KEY on (OrderID, LineNumber) to enforce unique row identification, a FOREIGN KEY on ProductID to enforce referential integrity with the Product table, a CHECK constraint ensuring Quantity &gt; 0, and a DEFAULT of 0 on DiscountPercent declared as NOT NULL — all four business rules are satisfied precisely.

**You picked:** CREATE TABLE SalesOrderDetail ( OrderID INT NOT NULL, LineNumber INT NOT NULL, ProductID INT NOT NULL, Quantity INT NOT …

</details>

### ☐ 148. Udemy Set 3, Q12

You are a data engineer using a SQL database in Microsoft Fabric. You need a sequence object named dbo.OrderIDSequence that generates order identifiers starting at 1000, increasing by 5 each time, and never exceeding 9999. When the maximum is reached the sequence must return to its starting point and continue issuing values rather than raising an error. Which statement creates this sequence?

```sql
CREATE SEQUENCE dbo.OrderIDSequence
AS INT
START WITH 1000
INCREMENT BY 5
```

<details>
<summary>Show answer</summary>

**Answer** (your file lost the full code; this version is written by me from the explanation):

```sql
CREATE SEQUENCE dbo.OrderIDSequence AS int
    START WITH 1000 INCREMENT BY 5
    MINVALUE 1000 MAXVALUE 9999
    CYCLE;
```

**Why:** The start, increment, and bounds match the stated rules, and CYCLE instructs the engine to restart at the minimum value instead of raising an error at the ceiling. Setting the minimum equal to the start value ensures the restart returns to 1000.

</details>

### ☐ 151. Udemy Set 3, Q15

A SQL database in Microsoft Fabric already contains a sequence object named dbo.OrderSequence. You need new rows inserted into dbo.Orders to receive the next sequence value automatically when the application's INSERT statement does not supply an OrderID, while still allowing an existing OrderID to be supplied explicitly during a data migration. Which approach should you use?

<details>
<summary>Show answer</summary>

**Answer:** Add a DEFAULT constraint on the OrderID column that calls NEXT VALUE FOR dbo.OrderSequence.

**Why:** A default constraint supplies the next sequence value only when the INSERT statement omits the column, which is exactly the required behaviour. An explicit value provided during migration overrides the default with no additional configuration.

**You picked:** Create an AFTER INSERT trigger that updates OrderID with the next sequence value.

</details>

---

## Functions, views and table-valued functions

### ☐ 113. Udemy Set 2, Q2

You are a data engineer at a retail company using a SQL database in Microsoft Fabric. Reporting teams repeatedly write the same filter logic against the SalesTransaction table. You need to create a reusable object that accepts a start date and an end date as parameters, returns the matching transaction rows with two derived columns for tax amount and net revenue, and can be referenced in the FROM clause of a query and joined to the DimProduct table. The object must consist of a single SELECT statement so the query optimizer can expand its definition into the calling query. Which type of object should you create?

<details>
<summary>Show answer</summary>

**Answer:** An inline table-valued function that accepts the start date and end date and returns a single SELECT statement containing the transaction rows and the two derived columns.

**Why:** An inline table-valued function is defined as one SELECT statement with parameters, returns a rowset, and can be referenced in a FROM clause and joined like a table. Because the optimizer expands the function definition into the calling query, it also avoids the estimation problems associated with multi-statement alternatives.

**You picked:** A stored procedure that accepts the start date and end date and returns the transaction rows with a SELECT statement.

</details>

### ☐ 132. Udemy Set 2, Q21

A data engineer at a retail company is working in Microsoft Fabric and needs to implement a reusable calculation in a SQL database in Microsoft Fabric. The engineer must create a scalar function that accepts an integer parameter representing a product's base price in cents and returns the price formatted as a decimal value in dollars (e.g., an input of 1999 returns 19.99). The function will be called frequently within SELECT statements across multiple reports. Which T-SQL statement correctly creates this scalar function in the database?

<details>
<summary>Show answer</summary>

**Answer:**

```sql
CREATE FUNCTION dbo.ConvertCentsToDollars (@PriceCents INT)
RETURNS DECIMAL(10, 2)
AS
BEGIN RETURN CAST(@PriceCents AS DECIMAL(10, 2)) / 100;
END
```

**Why:** Casting the integer input to DECIMAL(10, 2) before the division makes the expression a decimal division, so the fractional part is preserved. An input of 1999 yields 19.99, matching the declared return type of DECIMAL(10, 2), and the object is correctly created as a scalar function so it can be called from a SELECT list.

**You picked:** CREATE FUNCTION dbo.ConvertCentsToDollars (@PriceCents INT)RETURNS DECIMAL(10, 2)ASBEGIN DECLARE @Result DECIMAL(10, …

</details>

### ☐ 134. Udemy Set 2, Q23

You are a data engineer at a retail company using a SQL database in Microsoft Fabric. You need to build a reusable object that returns a rowset of monthly sales summaries for a supplied fiscal year. The logic cannot be expressed as a single SELECT statement: it must first load candidate rows into a table variable, apply several conditional UPDATE statements that adjust figures for returns and supplier rebates, and only then return the finished rows. The object must still be referenced in a FROM clause and joined to other tables. Which type of object should you create?

<details>
<summary>Show answer</summary>

**Answer:** A multi-statement table-valued function that declares a table variable, populates and adjusts it with procedural statements, and returns the table variable.

**Why:** A multi-statement table-valued function declares an explicitly defined return table, allows several procedural statements to populate and modify it, and still exposes its result in a FROM clause. This is the only function type that supports staged logic while remaining joinable.

**You picked:** An inline table-valued function with a single RETURN SELECT statement.

</details>

---

## Stored procedures and error handling

### ☐ 94. Udemy Set 1, Q8

You are a data engineer working with Microsoft Fabric. You are developing a stored procedure in a SQL database in Microsoft Fabric to process customer orders. The procedure must insert a new record into the Orders table and then update the Inventory table. If either operation fails, roll back all changes and record the error details in the ErrorLog table.

You write the following T-SQL code:

```sql
CREATE PROCEDURE usp_ProcessOrder
@CustomerID INT,
@ProductID INT,
@Quantity INT
AS
BEGIN
BEGIN TRY
BEGIN TRANSACTION;
INSERT INTO Orders (CustomerID, ProductID, Quantity, OrderDate)
VALUES (@CustomerID, @ProductID, @Quantity, GETDATE());
UPDATE Inventory
SET StockLevel = StockLevel - @Quantity
WHERE ProductID = @ProductID;
COMMIT TRANSACTION;
END TRY
BEGIN CATCH
-- Replace this comment with the appropriate code
END CATCH
END;
```

Which code block should replace the comment (--) to ensure that the transaction is rolled back and the error details are recorded in the ErrorLog table?

<details>
<summary>Show answer</summary>

**Answer:**

```sql
IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
INSERT INTO ErrorLog (ErrorNumber, ErrorMessage, ErrorDate)VALUES (ERROR_NUMBER(), ERROR_MESSAGE(), GETDATE());
```

**Why:** This option first checks @@TRANCOUNT &gt; 0 to confirm an active transaction exists before issuing the rollback, which prevents a secondary error if no transaction is active. It then uses ERROR_NUMBER() and ERROR_MESSAGE() — the correct T-SQL error functions available within a CATCH block — to log accurate error details to the ErrorLog table.

**You picked:** ROLLBACK TRANSACTION;INSERT INTO ErrorLog (ErrorNumber, ErrorMessage, ErrorDate)VALUES (@@ERROR, ERROR_MESSAGE(), …

</details>

### ☐ 100. Udemy Set 1, Q14

You are a data engineer at a retail company working in Microsoft Fabric. You need to create a stored procedure in a SQL database in Microsoft Fabric that accepts a date parameter and returns aggregated daily sales totals for that date. The stored procedure must also handle cases where no sales data exists for the provided date by returning a result set with zero values rather than an empty result set. Which T-SQL statement correctly defines this stored procedure?

<details>
<summary>Show answer</summary>

**Answer:**

```sql
CREATE PROCEDURE usp_GetDailySales @SaleDate DATE
AS
BEGIN SELECT ISNULL(SUM(SalesAmount), 0) AS TotalSales, ISNULL(COUNT(OrderID), 0) AS TotalOrders, @SaleDate AS SaleDate
FROM dbo.SalesOrders
WHERE OrderDate = @SaleDate;
END;
```

**Why:** SUM over an empty set returns NULL, so wrapping it in ISNULL guarantees a numeric zero. COUNT already returns 0 for an empty set, so ISNULL around it is harmless but redundant. Because the outer SELECT is an ungrouped aggregate query, it always returns exactly one row, which means the procedure produces a single row of zeros rather than an empty result set when no sales exist for the supplied date. The CREATE PROCEDURE syntax and parameter declaration are also valid Transact-SQL.

**You picked:** CREATE OR REPLACE PROCEDURE usp_GetDailySales(@SaleDate DATE)ASBEGIN SELECT COALESCE(SUM(SalesAmount), 0) AS …

</details>

### ☐ 118. Udemy Set 2, Q7

You are a data engineer working in Microsoft Fabric. You need to write a T-SQL stored procedure that transfers funds between two bank accounts in a SQL database in Microsoft Fabric. The procedure must ensure that if the debit from the source account succeeds but the credit to the destination account fails, the debit is rolled back. Additionally, any error details must be captured and re-raised to the calling application. Which T-SQL implementation correctly satisfies these requirements?

```sql
CREATE PROCEDURE TransferFunds
@SourceAccount INT,
@DestAccount INT,
@Amount DECIMAL(18,2)
AS
BEGIN
BEGIN TRANSACTION;
BEGIN TRY
UPDATE Accounts
SET Balance = Balance - @Amount
WHERE AccountID = @SourceAccount;
UPDATE Accounts
SET Balance = Balance + @Amount
WHERE AccountID = @DestAccount;
COMMIT TRANSACTION;
END TRY
BEGIN CATCH
ROLLBACK TRANSACTION;
DECLARE @Msg NVARCHAR(2048) = ERROR_MESSAGE();
RAISERROR(@Msg, 16, 1);
END CATCH
```

<details>
<summary>Show answer</summary>

**Answer** (your file lost the full code; this version is written by me from the explanation):

```sql
BEGIN TRY
    BEGIN TRANSACTION;
    UPDATE Accounts SET Balance = Balance - @Amount WHERE AccountID = @SourceAccount;
    UPDATE Accounts SET Balance = Balance + @Amount WHERE AccountID = @DestAccount;
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
    THROW;
END CATCH
```

**Why:** This implementation wraps both UPDATE statements inside a single transaction with BEGIN TRANSACTION and COMMIT TRANSACTION, ensuring atomicity — if either update fails, the CATCH block executes ROLLBACK TRANSACTION to undo both operations. The use of THROW (without arguments) re-raises the original error with its full error number, severity, state, and message, satisfying the requirement to propagate error details to the calling application.

</details>

---

## Copilot and AI-assisted development tools

### ☐ 114. Udemy Set 2, Q3

A data engineer at a financial services company is using Microsoft Fabric's Copilot feature to generate T-SQL queries against a SQL database in Microsoft Fabric. The database contains tables with sensitive customer financial data, including personally identifiable information (PII). A security review is required before the team can proceed. Which security concern should the engineer prioritize reporting to the security team regarding the use of Copilot in this context?

<details>
<summary>Show answer</summary>

**Answer:** The natural language prompts and schema metadata submitted to Copilot may be sent to Microsoft's AI backend services, meaning sensitive table names, column names, and query context could leave the organizational boundary.

**Why:** When a user submits natural language prompts to Copilot in Microsoft Fabric, schema metadata such as table names, column names, and contextual information about the data model may be transmitted to Microsoft's AI backend to generate SQL. In environments with sensitive or regulated data such as PII in financial services, this data egress represents a genuine and documented security concern that must be reviewed against data residency, compliance, and privacy policies.

**You picked:** Copilot caches all generated SQL queries in a publicly accessible Azure Blob Storage container by default, making query …

</details>

### ☐ 172. Udemy Set 4, Q11

A developer wants GitHub Copilot to generate Transact-SQL that references the real tables, columns, and relationships of a SQL Server database, without pasting schema details into each chat prompt. Which action gives the assistant that awareness?

<details>
<summary>Show answer</summary>

**Answer:** Connect the Copilot chat session to the SQL Server Model Context Protocol server endpoint so the assistant can retrieve schema metadata on demand.

**Why:** The protocol gives the assistant a defined channel through which it can request metadata about the connected database. Because the schema is fetched when it is needed, suggestions reflect the current objects rather than a copy that drifts out of date.

**You picked:** Paste a sample of rows from the largest tables at the start of each session.

</details>

### ☐ 178. Udemy Set 4, Q17

A team develops a SQL Database Project in Visual Studio Code and wants GitHub Copilot to help write migration scripts that follow the team's conventions, such as explicit column lists instead of wildcard projections, error handling around modifications, and a fixed alias naming style. The conventions must apply automatically for every developer who clones the repository, without anyone restating them in each chat session. Which approach should the team use?

<details>
<summary>Show answer</summary>

**Answer:** Commit a custom instructions file to the repository so the conventions are supplied to Copilot automatically for everyone working in that repository.

**Why:** Instructions committed to the repository travel with the code, so every clone picks them up without individual configuration. Because they are version controlled, changes to the conventions are reviewed like any other change.

**You picked:** Add the conventions as comments at the top of each SQL file in the project.

</details>

---

## Entra ID, secrets and endpoint authentication

### ☐ 96. Udemy Set 1, Q10

A data engineering team at a financial services company is building a Microsoft Fabric solution that exposes analytical data through REST and GraphQL endpoints. The security team requires that all API access be authenticated using OAuth 2.0 tokens issued by Microsoft Entra ID, and that only specific service principals assigned to an approved security group should be permitted to query the endpoints. Additionally, the team must ensure that tokens cannot be reused after expiration and that access can be revoked immediately if a service principal is compromised. Which combination of configurations should the team implement to meet these requirements?

<details>
<summary>Show answer</summary>

**Answer:** Register an application in Microsoft Entra ID, assign the service principals to a security group, configure the Fabric workspace to use that security group for role-based access, and enable continuous access evaluation (CAE) on the Entra ID tenant to enforce near-real-time token revocation.

**Why:** Registering an application in Microsoft Entra ID and assigning service principals to a security group allows centralized, group-based access control that satisfies the requirement for only approved principals to access the endpoints. Enabling continuous access evaluation (CAE) ensures that revocation events—such as disabling a compromised service principal—are enforced within seconds rather than waiting for token expiration, directly meeting the immediate revocation requirement.

**You picked:** Register an application in Microsoft Entra ID, configure the Fabric REST and GraphQL endpoints to use API keys stored …

</details>

### ☐ 152. Udemy Set 3, Q16

An Azure Function with a SQL trigger binding has been assigned a system-assigned managed identity, and Microsoft Entra ID authentication is enabled on the target Azure SQL Database. The function still fails to connect. Which action must a database administrator take inside the database?

<details>
<summary>Show answer</summary>

**Answer:** Create a contained database user for the managed identity from the external provider and add it to an appropriate database role.

**Why:** Authentication only succeeds once a principal for the identity exists inside the database itself. Adding that user to a role such as a reader role then supplies the authorization needed to read the monitored table.

**You picked:** Restart the database so the new identity is recognized.

</details>

### ☐ 162. Udemy Set 4, Q1

An Azure DevOps pipeline deploys a SQL Database Project and currently contains a service principal client secret written in plain text in the YAML file, which is committed to the repository. The secret must be removed from source control while the pipeline continues to run unattended. What should be done?

<details>
<summary>Show answer</summary>

**Answer:** Store the secret in Azure Key Vault, link a variable group to that vault, and reference the variable in the pipeline so the value is retrieved at run time.

**Why:** The secret then lives only in the vault, and the pipeline holds a reference rather than a value. Access is granted to the pipeline's service connection identity, which also produces an audit trail of retrievals.

**You picked:** Encode the secret using base64 before committing it.

</details>

---

## Transactions, isolation and blocking

### ☐ 101. Udemy Set 1, Q15

A reporting workload in Azure SQL Database runs long analytical queries against tables that a transactional application writes to continuously. The reports must see a stable, committed view of the data for the duration of each query, and they must not block the writers or be blocked by them. Which concurrency setting should be applied?

<details>
<summary>Show answer</summary>

**Answer:** Enable snapshot isolation on the database and run the reporting transactions under SNAPSHOT isolation.

**Why:** Snapshot isolation serves readers from row versions taken at the start of the transaction, so they see a consistent committed state without acquiring shared locks. Writers proceed unimpeded because readers never block them and are never blocked by them.

**You picked:** Add a query hint that forces a table lock on each table the report reads.

</details>

### ☐ 109. Udemy Set 1, Q23

You are a data engineer working with a SQL database in Microsoft Fabric. Users report that a daily report query is taking significantly longer than usual to complete. You investigate and discover that the query is being blocked by a long-running transaction from a data ingestion pipeline that holds locks on several tables. You need to identify the blocking session and terminate it with minimal impact to other active queries. Which dynamic management view (DMV) should you query FIRST to identify the blocking session ID in the database?

<details>
<summary>Show answer</summary>

**Answer:** Query sys.dm_exec_requests and examine the blocking_session_id column to find the session that is blocking the report query.

**Why:** sys.dm_exec_requests contains a blocking_session_id column that directly identifies which session is blocking a given request. Querying this view and filtering for the blocked report query will immediately surface the session ID of the blocking transaction, making it the most direct first step for diagnosing blocking issues.

**You picked:** Query sys.dm_exec_query_stats and examine the total_elapsed_time column to find the longest-running query and assume it …

</details>

### ☐ 117. Udemy Set 2, Q6

A data engineering team is developing a SQL database in Microsoft Fabric that processes financial transactions. A long-running reporting query reads account balances multiple times during its execution. Concurrently, other transactions are continuously updating those balances. The team notices that the reporting query returns different balance values for the same account within a single execution, causing inconsistent report totals. The team must use a pessimistic, lock-based isolation level. Which is the least restrictive lock-based transaction isolation level that eliminates the anomaly the team is observing?

<details>
<summary>Show answer</summary>

**Answer:** REPEATABLE READ

**Why:** REPEATABLE READ holds shared locks on every row it reads until the end of the transaction, which prevents another transaction from modifying those rows. That eliminates the non-repeatable read the team observed, and it is the least restrictive lock-based level that does so. It still permits phantom rows, which the scenario does not require preventing.

**You picked:** READ UNCOMMITTED

</details>

---

## Monitoring and performance analysis

### ☐ 130. Udemy Set 2, Q19

A data engineering team at a financial services company uses Azure SQL Database to support a critical reporting application. The team needs to monitor the following requirements:- Track slow-running queries that exceed a 5-second execution threshold- Correlate database performance issues with application-layer exceptions- Retain diagnostic data for 90 days for compliance auditing Which Azure Monitor configuration should the team implement to meet all three requirements?

<details>
<summary>Show answer</summary>

**Answer:** Enable Azure SQL Database diagnostic settings to send metrics and logs to a Log Analytics workspace. Configure Application Insights to instrument the reporting application and link it to the same Log Analytics workspace using Azure Monitor Logs. Set the Log Analytics workspace data retention to 90 days.

**Why:** Sending Azure SQL Database diagnostics (including QueryStoreRuntimeStatistics) to a Log Analytics workspace enables KQL-based queries to identify slow-running queries exceeding 5 seconds. Linking Application Insights to the same Log Analytics workspace via Azure Monitor Logs (workspace-based Application Insights) allows cross-resource correlation of database performance data with application exceptions in a single interface, and the workspace retention can be set to 90 days to satisfy the compliance requirement.

**You picked:** Enable Azure SQL Database diagnostic settings to send logs to Azure Event Hubs. Configure Application Insights to send …

</details>

### ☐ 138. Udemy Set 3, Q2

During a business-critical reporting window, users report that dashboards backed by a SQL database in Microsoft Fabric have stopped returning. A data engineer needs to see which requests are currently executing or queued right now, how long each has been running, and which of them are consuming the most resources, so that a single offending request can be identified while the incident is still in progress. Which approach should the engineer take?

<details>
<summary>Show answer</summary>

**Answer:** Open the Performance Dashboard for the SQL database in Fabric from the Performance summary button in the query editor, and review its current queries and blocking queries views to see what is running, for how long, and which requests are consuming the most resources.

**Why:** Microsoft Learn documents the Performance Dashboard as the built-in monitoring surface for a SQL database in Microsoft Fabric, opened from the Performance summary button in the query editor or from the item's context menu. It gives a one-stop view of the performance status of the database with query-level analysis and identification, including current blocking queries with session ID, blocking session ID and request status, which is what allows a single offending request to be isolated while an incident is still in progress.

**You picked:** Export the server activity log and analyse it offline.

</details>

### ☐ 159. Udemy Set 3, Q23

A data engineer is investigating a sales aggregation query that has grown steadily slower over the past week. The engineer needs to determine whether the query is now running under a different execution plan than before, and to compare its recent average duration and CPU time against the values recorded when it was performing well, without building any custom collection. Which feature should the engineer use?

<details>
<summary>Show answer</summary>

**Answer:** Use Query Store and review its regressed queries view to compare plans and runtime statistics across the period.

**Why:** Query Store persists query texts, the plans chosen for them, and aggregated runtime statistics over configurable time intervals. Its regressed queries view surfaces exactly the case where a query has more than one plan and the recent plan performs worse than an earlier one.

**You picked:** Rebuild statistics on the underlying tables and rerun the query.

</details>

---

## Table types: temporal, ledger, memory-optimized, external

### ☐ 88. Udemy Set 1, Q2

A financial services company uses a SQL database in Microsoft Fabric. They need to track all changes made to a customer account balance table over time so that auditors can query the exact state of any account balance as it existed on any given date in the past. The solution must automatically maintain historical records without requiring custom application logic. Which type of specialized table should you implement?

<details>
<summary>Show answer</summary>

**Answer:** A temporal table configured with SYSTEM_TIME versioning to automatically capture and retain historical row versions with valid time periods.

**Why:** A system-versioned temporal table automatically maintains a history table that stores previous row versions along with their valid time periods (SysStartTime and SysEndTime). Auditors can use the FOR SYSTEM_TIME AS OF clause to query the exact state of any account balance at any point in the past, with no custom application logic required.

**You picked:** A ledger table configured with LEDGER = ON to provide cryptographic verification of all historical changes to the …

</details>

### ☐ 156. Udemy Set 3, Q20

An order intake table in SQL Server receives extremely high concurrent insert rates from many sessions, and monitoring shows that latch contention on the last page of the clustered index is the dominant wait. The rows are short-lived and are moved to a reporting table within minutes. Which table design should be considered?

<details>
<summary>Show answer</summary>

**Answer:** Implement the intake table as a memory-optimized table with a hash index on the insert key.

**Why:** Memory-optimized tables use a lock-free and latch-free structure, which removes the page-level contention that is dominating the workload. A hash index suits the point lookups used when rows are subsequently moved out.

**You picked:** Partition the table by order date to spread inserts across partitions.

</details>

---

## Graph tables

### ☐ 142. Udemy Set 3, Q6

A fraud analysis team models accounts as node tables and money movements as a Transfers edge table in Azure SQL Database. Analysts need to find funds that reach a flagged account through a chain of intermediate accounts, where the number of hops is not known in advance and may be anywhere from two to six. Which querying approach should be used?

<details>
<summary>Show answer</summary>

**Answer:** Use the SHORTEST_PATH function with a recursive edge pattern and an occurrence quantifier, and project the traversed path with the aggregate path functions.

**Why:** A recursive pattern with a quantifier lets one expression match chains of varying length up to a bound. The path aggregate functions then return the sequence of nodes traversed so the chain can be inspected.

**You picked:** Replace the graph tables with a self-referencing rowstore table and a nested loop in application code.

</details>

### ☐ 160. Udemy Set 3, Q24

You have an Employee node table, a Department node table, and a WorksIn edge table in Azure SQL Database. You need a query that returns pairs of employees who work in the same department, together with the department name, using the MATCH operator. Which expression correctly forms the pattern?

<details>
<summary>Show answer</summary>

**Answer:**

```sql
MATCH(e1-(w1)->d<-(w2)-e2) with two aliases of the WorksIn edge table and a filter excluding the case where both employees are the same row.
```

**Why:** Aliasing the edge table twice lets each traversal bind to a separate WorksIn row while both arrive at the same department node. Adding a predicate that the two employee keys differ removes the trivial self-pairing.

**You picked:** MATCH(e1-&gt;d-&gt;e2) written without naming the edge table.

</details>

---

## Partitioning

### ☐ 166. Udemy Set 4, Q5

An architect is designing partitioning for a large transaction table in SQL Server that will also carry a clustered index and two nonclustered indexes. Monthly data must be removed by switching out the oldest partition as a metadata-only operation. What must be true of the indexes for the switch to succeed?

<details>
<summary>Show answer</summary>

**Answer:** Every index must be partitioned on the same column using the same partition function and scheme as the table, so the indexes are aligned.

**Why:** A partition switch is a metadata operation only when the source and target share an identical physical layout, which requires every index to be aligned with the table. An unaligned index has no single partition to move, so the engine rejects the switch.

**You picked:** The nonclustered indexes must be dropped before each switch and recreated afterwards.

</details>

### ☐ 180. Udemy Set 4, Q19

A five hundred million row transaction table in Azure SQL Database is partitioned by a partition function on the transaction date column. Analysts filter almost every query on a date range, but execution plans show that all partitions are being read. Investigation reveals the queries filter on an expression that wraps the partitioning column in a date conversion function. What should be changed?

<details>
<summary>Show answer</summary>

**Answer:** Rewrite the predicate so the partitioning column is compared directly to a date range rather than being wrapped in a function.

**Why:** Partition elimination requires the optimizer to relate the predicate to the partitioning column, which a function applied to that column prevents. Expressing the filter as a range comparison on the bare column allows the optimizer to discard the partitions that cannot contain matching rows.

**You picked:** Remove partitioning from the table and rely on a nonclustered index on the date column.

</details>

---

## Source control, branches and pull requests

### ☐ 128. Udemy Set 2, Q17

A data engineering team is using SQL Database Projects in Visual Studio Code with the SQL Database Projects extension to manage schema changes for a Microsoft SQL database in Microsoft Fabric. Two developers, Alice and Bob, are working on separate feature branches. Alice modifies the dbo.SalesOrders table to add a DiscountAmount column, and Bob modifies the same table to add a TaxAmount column. Both developers submit pull requests to merge their changes into the main branch. Alice's pull request is merged first. When Bob attempts to complete his pull request, a merge conflict is detected in the dbo.SalesOrders.sql file. What is the recommended approach for Bob to resolve this conflict before his pull request can be merged?

<details>
<summary>Show answer</summary>

**Answer:** Bob should rebase or merge the latest main branch into his feature branch, manually edit the conflicting dbo.SalesOrders.sql file to include both the DiscountAmount and TaxAmount column definitions, verify the project builds successfully, and then push the resolved changes to update his pull request.

**Why:** The recommended approach is to integrate the latest main branch into the feature branch (via rebase or merge), manually resolve the conflict by editing the SQL file to include both column definitions, confirm the project compiles without errors, and push the updates. This follows standard Git-based CI/CD practices for SQL Database Projects and ensures that all schema changes from both developers are preserved before the pull request is completed.

**You picked:** Bob should revert Alice's pull request from the main branch, merge his own pull request first, and then ask Alice to …

</details>

### ☐ 168. Udemy Set 4, Q7

A team stores a SQL Database Project in Azure Repos. Changes to files under the folder that holds financial schema objects must be reviewed by the Finance Data Governance group before they can merge into main, and the continuous integration build must run automatically on every pull request that targets main. Which combination of Azure DevOps configurations meets these requirements with the least administrative effort?

<details>
<summary>Show answer</summary>

**Answer:** Apply a branch policy to main that requires a minimum number of reviewers, add an automatic reviewer rule scoped to the financial schema path naming the Finance Data Governance group, and configure the build validation policy so the pipeline runs on pull requests targeting main.

**Why:** Branch policies attach the rules to the protected branch itself, so every pull request into main inherits them. Scoping the automatic reviewer rule to a path applies the governance requirement only to the folder that needs it, and build validation ties the pipeline run to the pull request.

**You picked:** Configure a scheduled pipeline that emails the governance group whenever files in that folder change.

</details>

---

## External models, credentials and model choice

### ☐ 95. Udemy Set 1, Q9

A data engineering team at a financial services company is building a semantic search solution over a SQL database in Microsoft Fabric. They want to use an Azure OpenAI Service embedding model (text-embedding-3-large) that is already deployed in their Azure subscription. The team needs to reference that deployment from T-SQL so that embeddings can be generated inside the database, without any API key or endpoint URL appearing in the queries themselves. Which approach should the team use?

<details>
<summary>Show answer</summary>

**Answer:** Create a database-scoped credential for the Azure OpenAI endpoint, then run CREATE EXTERNAL MODEL specifying LOCATION, API_FORMAT = 'Azure OpenAI', MODEL_TYPE = EMBEDDINGS, MODEL = 'text-embedding-3-large' and CREDENTIAL, and reference the model by name from AI_GENERATE_EMBEDDINGS.

**Why:** Microsoft Learn documents CREATE EXTERNAL MODEL as the statement that creates a database object holding the location, authentication method and purpose of an AI model inference endpoint, and it applies to SQL database in Microsoft Fabric. AI_GENERATE_EMBEDDINGS then generates vectors by naming that external model, so the endpoint address and credential live in the object definition rather than in every query.

**You picked:** Store the Azure OpenAI Service API key in Azure Key Vault and paste the key into each T-SQL statement that calls the …

</details>

### ☐ 181. Udemy Set 4, Q20

The same retailer now sends both a product photograph and its accompanying description to an Azure OpenAI model, and requires that every response conform exactly to a fixed schema with a defined set of category values, a numeric confidence, and no additional properties. Records that deviate from the schema currently have to be rejected and retried downstream. Which approach should the team adopt?

<details>
<summary>Show answer</summary>

**Answer:** Use a model deployment that accepts image and text input in the same message and supply a JSON schema in the response format so generation is constrained to that exact structure.

**Why:** A multimodal deployment lets the photograph and the description be evaluated together in one request, which is what the classification depends on. Supplying an explicit schema rather than a general JSON instruction constrains field names, types, and permitted values, which removes the downstream rejection loop.

**You picked:** Raise the maximum token limit so the model has room to produce well-formed output.

</details>

---

## Embedding generation and maintenance

### ☐ 116. Udemy Set 2, Q5

A developer needs to populate an embedding column for several thousand product descriptions held in Azure SQL Database, using a model deployment that has already been registered in the database as an external model. The work must be done in T-SQL without exporting the rows to an application tier. Which approach should the developer use?

<details>
<summary>Show answer</summary>

**Answer:** Reference the registered external model from a T-SQL statement that generates embeddings for the description column and writes the resulting vectors into the embedding column.

**Why:** Registering the model first means the endpoint and its credential are already encapsulated, so the generating statement refers to the model by name. Producing and storing the vectors in one set-based operation keeps the data in the database and avoids an application round trip.

**You picked:** Export the descriptions to a file, generate embeddings with an external script, and bulk load the results back.

</details>

### ☐ 158. Udemy Set 3, Q22

You are designing the ingestion step for a semantic product search solution over a SQL database in Microsoft Fabric catalogue table containing ProductID, ProductName, CategoryName, ProductDescription, Price, StockQuantity, and LastRestockedDate. Users will search in natural language and will also expect to narrow results by category and price range. You must decide how to divide the columns between the text that is embedded and the data stored alongside each vector. Which approach should you use?

<details>
<summary>Show answer</summary>

**Answer:** Embed the descriptive text columns and store the identifier, category, price, and date columns as separate retrievable and filterable fields alongside each vector.

**Why:** Only the columns that carry natural language meaning belong in the embedded text, because that is what similarity is computed over. Keeping the structured attributes as separate fields lets category and price act as filters and as returned metadata without polluting the vector.

**You picked:** Embed only the product identifier so that each vector maps cleanly back to a row.

</details>

---

## Indexes and columnstore

### ☐ 155. Udemy Set 3, Q19

You are designing a FactSales table in Azure SQL Database that will hold 500 million rows. Analysts run aggregations over SalesAmount and Quantity that filter on SaleDateKey and group by ProductKey and StoreKey, and these queries scan very large portions of the table. Single-row lookups are not part of the workload, and storage size should be kept as low as practical. Which table design should you implement?

<details>
<summary>Show answer</summary>

**Answer:** Create the table with a clustered columnstore index so data is stored column by column with high compression and batch mode execution.

**Why:** Columnar storage reads only the columns an aggregation touches and compresses repeated values heavily, which addresses both the performance and the size requirement. Batch mode processing then evaluates rows in groups rather than one at a time, which suits large grouped aggregates.

**You picked:** Partition the table by StoreKey and leave it as rowstore.

</details>
