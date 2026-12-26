# DP-800: second batch of starttest items pending merge into the master bank

Same situation as `claude/dp-800-starttest-pending-merge.md`: the master doc is too large to edit in this session. Each block below should replace the summary row named under it, or be added to the section named.

Already in the master, so not repeated here: on-screen Q4 (Customers SELECT), Q5 (auditing, see the first merge file), Q6 (Sales.Orders partitioning), Q7 (Project1 merge conflict), Q12 (GraphQL stored procedure for Order and OrderDetail), Q14 (App Service Service Connector), Q16 (Data API Builder read-only Table1).

| Item | Merge into | Replaces summary row |
|---|---|---|
| Starttest Q8 (masking CardNumber) | Section 13 | none (new) |
| Starttest Q9 (DAB REST cache TTL and level) | Section 11 | row 55 |
| Starttest Q10 (vCore Hyperscale for 6 TB) | Section 23 | row 56 |
| Starttest Q11 (GitHub Actions deploy and test) | Section 2 or 3 | none (new) |
| Starttest Q13 (remove Azure OpenAI key from dbo.GetEmbedding) | Section 7 | row 58 |
| Starttest Q15 (reduce logical reads on Orders) | Section 9 | row 59 |
| Starttest Q17 (schema drift reconciliation) | Section 1 or 2 | none (new) |

---

#### Starttest Q8 (starttest.com, ITD version)

**Question**

You have a SQL database in Microsoft Fabric that contains a table named Sales.Payments. The table stores payment records and includes a CardNumber column of type varchar(19). A database role named SupportAgent has SELECT permission on Sales.Payments and does not have UNMASK permission. You need to configure masking for CardNumber. The solution must meet the following requirements: show masked values to members of SupportAgent; leave stored values unchanged; expose only the last four characters; hide all leading characters. Which masking function pattern should you use?

**Options**

- A. A default string mask
- B. A custom text mask that exposes four leading characters and zero trailing characters
- C. An email-address mask
- D. A custom text mask that exposes zero leading characters and four trailing characters

**Correct answer:** D

**Rationale (shown on screen):** The correct masking pattern is a custom text mask that exposes zero leading characters and four trailing characters, because support agents need only the last four characters while all leading characters must remain hidden. A default mask would not preserve the final four characters needed for payment confirmation, an email-address mask is intended for email-shaped values and can expose a leading character, and a custom text mask that exposes leading characters would violate the requirement to hide all leading characters.

Screen result: D marked correct; A, B and C marked incorrect. Objective: 2.1 Implement data security and compliance.

---

#### Starttest Q9 (starttest.com, ITD version)

**Question**

You have a Data API Builder configuration that has a global cache TTL of 5 seconds. An entity named Entity1 is exposed by REST. Entity1 receives repeated queries. The application runs across multiple instances and uses a distributed cache. You need to configure caching for Entity1. The solution must meet the following requirements: cache responses for one minute; share cached responses across instances; override the global TTL for this entity. How should you configure caching?

**Answer area (options shown: TTL 0, 5, 60, omitted; cache level L1, L1L2, None, omitted)**

- TTL: 60
- Cache level: L1L2

**Rationale (shown on screen):** The correct TTL is 60 because the entity must cache responses for one minute instead of inheriting the global 5-second value. The correct cache level is L1L2 because the application uses a distributed cache and cached responses must be shared across multiple instances. L1 is in-memory only, 5 or omitted would not meet the one-minute requirement, and disabling or omitting the cache level would not meet the shared-cache requirement.

Verify this: the selected dropdown values were not visible in the captured images, so both answers are taken from the rationale. Objective: 2.4 Integrate SQL solutions with Azure services.

---

#### Starttest Q10 (starttest.com, ITD version)

**Question**

You have an on-premises SQL Server database named Database1. Database1 is 6 TB and grows by 1 TB each year. A migration assessment includes CPU and memory baselines. Database1 runs production workloads throughout the day and batch workloads overnight. You plan to migrate Database1 to a single Azure SQL database. You need to recommend a database configuration. The solution must meet the following requirements: support current and expected storage growth; use CPU and memory baselines for sizing; keep compute resources continuously allocated. Which configuration should you recommend?

**Options**

- A. vCore purchasing model, Hyperscale service tier, and provisioned compute
- B. vCore purchasing model, Hyperscale service tier, and serverless compute
- C. vCore purchasing model, General Purpose service tier, and serverless compute
- D. vCore purchasing model, Business Critical service tier, and provisioned compute
- E. DTU purchasing model, Premium tier, and fixed DTU allocation

**Correct answer:** A

**Rationale (shown on screen):** The correct configuration uses the vCore purchasing model, Hyperscale, and provisioned compute because the database size and growth require Hyperscale, CPU and memory baselines map to vCore sizing, and the workload requires continuously allocated compute. Business Critical and General Purpose do not meet the storage requirement, DTU does not align directly to CPU and memory baselines, and serverless compute does not meet the continuously allocated compute requirement.

Screen result: A marked correct; B, C, D and E marked incorrect. Objective: 2.2 Optimize database performance.

---

#### Starttest Q11 (starttest.com, ITD version)

**Question**

You have a GitHub Actions workflow that builds a SQL Database Project named Project1.sqlproj and produces Project1.dacpac. The repository contains: a C# database test project named TestProject1.csproj; a secret named TEST_SQL_CONNECTION_STRING for a dedicated Azure SQL test database. You need to validate database changes before promotion. The solution must meet the following requirements: deploy the latest .dacpac to the test database before tests run; run the C# database tests in the workflow; stop the workflow when a database test fails. Which actions should the workflow perform? Drag the appropriate actions to the correct targets. Each action may be used once, more than once, or not at all.

**Actions:** dotnet build; dotnet publish; dotnet test; sqlcmd input; sqlpackage Extract; sqlpackage Publish.

**Answer area (targets)**

- Deploy database project: sqlpackage Publish
- Run integration tests: dotnet test

**Rationale (shown on screen):** The workflow should use sqlpackage Publish to deploy the built .dacpac to the test database and then use dotnet test to run the C# database test project. dotnet build builds the project but does not deploy the artifact, dotnet publish packages an application instead of running tests, sqlpackage Extract creates a package from an existing database, and sqlcmd input does not deploy a .dacpac or run the test project.

Verify this: the drop zones were not visible in the screenshots, so both answers are taken from the rationale. Objective: 2.3 Implement CI/CD by using SQL Database Projects.

---

#### Starttest Q13 (starttest.com, ITD version)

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

---

#### Starttest Q15 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.Orders. The table has 80 million rows, a clustered index on OrderID, and a nonclustered index named IX_Orders_CustomerID on CustomerID. Users report high logical reads for the following query when a customer has many orders: SELECT OrderDate, TotalAmount, ShippingAddress FROM dbo.Orders WHERE CustomerID = @CustomerID. The actual execution plan shows a Nonclustered Index Seek on IX_Orders_CustomerID followed by repeated Key Lookup operations. The estimated and actual row counts are similar. You need to reduce logical reads while preserving the existing search predicate. What should you do?

**Options**

- A. Add the returned columns as included columns to IX_Orders_CustomerID.
- B. Update statistics on dbo.Orders by using FULLSCAN.
- C. Add a FORCESEEK hint for IX_Orders_CustomerID.
- D. Create a nonclustered index on dbo.Orders(OrderDate).

**Correct answer:** A

**Rationale (shown on screen):** The correct action is to add the returned columns as included columns to IX_Orders_CustomerID because the existing index supports the seek, but the query must perform repeated Key Lookup operations to retrieve missing columns. Updating statistics is not indicated because estimated and actual row counts are similar, an index on OrderDate does not support the CustomerID predicate, and a FORCESEEK hint would not remove the missing-column lookups.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 2.2 Optimize database performance.

---

#### Starttest Q17 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 and an SDK-style SQL Database Project named Project1 in Git. A pipeline builds Project1.sqlproj into a .dacpac and publishes to Database1 after approval. A production hotfix added Column1 to dbo.Table1 directly in Database1. A monitoring tool also created dbo.Table2 directly in Database1. Neither change exists in Project1. You need to reconcile schema drift in source control. The solution must meet the following requirements: keep the approved Column1 change; exclude dbo.Table2; let reviewers inspect the T-SQL before publishing. Which sequence should you use?

**Options**

- A. Extract Database1 to a .dacpac, replace the pipeline artifact, generate a script, and publish after approval.
- B. Compare Project1 to Database1, apply only Column1 to Database1, commit and build, generate a script, and publish after approval.
- C. Compare Database1 to Project1, apply only Column1 to Project1, commit and build, generate a script, and publish after approval.
- D. Extract Database1 into Project1, commit all differences, build the project, generate a script, and publish after approval.

**Correct answer:** C

**Rationale (shown on screen):** The correct sequence compares the live database to the project, selects only the approved drift, applies that change to the project, and then uses a script artifact so reviewers can inspect the incremental T-SQL before deployment. Reversing the compare direction would not bring the approved hotfix into source control, extracting all object files would also bring in the monitoring table, and replacing the pipeline artifact with an extracted .dacpac bypasses the controlled source-based deployment model.

Screen result: C marked correct; A, B and D marked incorrect. Objective: 2.3 Implement CI/CD by using SQL Database Projects.
