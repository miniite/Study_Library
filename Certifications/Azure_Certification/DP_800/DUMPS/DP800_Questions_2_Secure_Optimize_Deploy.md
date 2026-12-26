# DP-800 questions: Secure, optimize, deploy and integrate

Built from the files in `Ref/`, which are unchanged. The sources are third-party sites and none is verified as official Microsoft material.
Blocks marked PARTIAL and the summary tables do not have the full question and options. Check any "Verify" note before relying on an answer.
Starttest Q25, Q27, Q28, Q35, Q37 and Q43 have dropdown selections inferred from the rationale or an earlier summary. Starttest Q48 has an answer-key conflict: the screen marks A, the rationale describes C.
"My attempt" is the result recorded for your Udemy attempt, with the option you picked where it was wrong.

## Topics

| Topic | Question blocks | Summary-only |
|---|---|---|
| [1. Security: RLS, masking, encryption and permissions](#1-security-rls-masking-encryption-and-permissions) | 13 | 1 |
| [2. Entra ID, secrets and endpoint authentication](#2-entra-id-secrets-and-endpoint-authentication) | 4 | 1 |
| [3. Transactions, isolation and blocking](#3-transactions-isolation-and-blocking) | 6 | 2 |
| [4. Indexes and columnstore](#4-indexes-and-columnstore) | 4 | 5 |
| [5. Partitioning](#5-partitioning) | 4 | 2 |
| [6. Monitoring and performance analysis](#6-monitoring-and-performance-analysis) | 6 | 0 |
| [7. Service tiers and migration](#7-service-tiers-and-migration) | 1 | 0 |
| [8. Database projects, CI/CD and deployment](#8-database-projects-cicd-and-deployment) | 12 | 0 |
| [9. Source control, branches and pull requests](#9-source-control-branches-and-pull-requests) | 5 | 2 |
| [10. Data API builder (REST and GraphQL)](#10-data-api-builder-rest-and-graphql) | 13 | 1 |

## 1. Security: RLS, masking, encryption and permissions

#### 125. Udemy Set 2, Q14

**Question**

A financial services company stores customer Social Security Numbers in an Azure SQL Database. The security team requires that database administrators and cloud operators must never be able to read plaintext values, even when querying the table directly. The application team has confirmed the client can be updated to use a driver that supports client-side encryption, and the only query pattern against the column is an exact-match lookup used to locate a single customer record. Which encryption approach should you implement?

**Correct answer:** Implement Always Encrypted with the column master key stored in Azure Key Vault and configure the column with deterministic encryption.

**Explanation (correct option):** Always Encrypted performs encryption and decryption inside the client driver, so the database engine and anyone with administrative access only ever see ciphertext. Deterministic encryption produces the same ciphertext for the same input, which is what allows the exact-match lookup to continue working.

**Overall explanation:** Always Encrypted separates the people who manage the data from the people who may read it by moving cryptographic operations into the client driver. The column master key is held in an external store such as Azure Key Vault, so administrators of the database never possess the key needed to decrypt column values. Encryption type then determines which query patterns survive: deterministic encryption always produces the same ciphertext for a given plaintext, which preserves equality comparisons, joins, and grouping. Transparent Data Encryption and Dynamic Data Masking both leave plaintext visible to privileged sessions and therefore fail the stated requirement. Matching the encryption type to the required query pattern is the key decision in this scenario.

*Domain (Udemy):* Implement data security and compliance

*My attempt:* Correct.

#### 126. Udemy Set 2, Q15

**Question**

A data engineering team at a financial services company uses Microsoft Fabric to process sensitive customer transaction data. The compliance team requires a complete audit trail of all data access and modification activities within the Fabric workspace. A Fabric administrator needs to enable auditing so that activities such as dataset queries, report views, and pipeline executions are captured and available for review. Which action should the administrator take to meet this requirement?

**Correct answer:** Enable the audit log search in the Microsoft Purview compliance portal and ensure that Microsoft Fabric activities are included in the unified audit log.

**Explanation (correct option):** Microsoft Fabric activity auditing is integrated with the Microsoft Purview compliance portal through the unified audit log. An administrator must ensure audit log search is enabled in the Microsoft Purview compliance portal, after which Fabric-specific activities (such as dataset access, report views, and pipeline runs) are captured and available for compliance review and investigation.

**Overall explanation:** Auditing in Microsoft Fabric surfaces through the unified audit log rather than through a per-workspace setting. Activities such as item access, dataset queries, report views, and pipeline runs are emitted as records that are collected centrally once audit log search is enabled for the organization. Compliance staff then search that log by activity type, user, workspace, or time range to reconstruct who did what and when. Because the log spans other Microsoft services as well, investigations that cross service boundaries stay in one place. Enabling the search capability is the administrative prerequisite, after which the records become available for review and export.

*Domain (Udemy):* Implement data security and compliance

*My attempt:* Correct.

#### 129. Udemy Set 2, Q18

**Question**

Regional sales managers query a Sales table in Azure SQL Database through a shared application, and each manager must see only the rows for their own region. The restriction must be enforced by the database rather than by the application, and existing queries must not be rewritten. Which approach should be implemented?

**Correct answer:** Create an inline table-valued function that evaluates the caller's identity against the region column, and bind it to the table with a security policy as a filter predicate.

**Explanation (correct option):** A filter predicate is applied by the engine to every query against the table, so the restriction cannot be bypassed by querying the table directly. Because it is transparent, existing queries continue to run unchanged and simply return fewer rows.

**Overall explanation:** Row-level security moves a filtering rule from application code into the engine, where it is applied consistently to every session. The rule itself is written as an inline table-valued function that receives the column to be evaluated and returns a row when access is permitted, typically by comparing the caller's identity against a mapping of users to regions. A security policy then binds that function to the table as a filter predicate, after which every select, update, and delete is silently constrained. Because the predicate is applied by the optimizer as part of the query, existing statements need no modification and there is no way to read around it. Writing the predicate function to be schema-bound and inline is important, since the optimizer must be able to fold it into the calling plan.

*Domain (Udemy):* Implement data security and compliance

*My attempt:* Incorrect. Picked: Add a WHERE clause on the region column in every application query.

#### 161. Udemy Set 3, Q25

**Question**

A financial services company has already protected a CreditCardNumber column in Azure SQL Database with Always Encrypted using randomized encryption, with the column master key held in Azure Key Vault. A new reporting requirement asks analysts to run range predicates and pattern searches against a separate EncryptedAnnualIncome column without the database engine or its administrators ever gaining access to plaintext outside a protected boundary. Which approach allows these richer predicates while preserving the protection guarantee?

**Correct answer:** Configure Always Encrypted with secure enclaves and enable the enclave-capable key so that range and pattern predicates are evaluated inside the protected enclave.

**Explanation (correct option):** Secure enclaves create an isolated region of memory that the database engine itself cannot inspect, where the driver can delegate operations on encrypted data. This permits comparison and pattern matching over randomized-encrypted columns while plaintext never becomes visible to administrators.

**Overall explanation:** Standard Always Encrypted restricts server-side computation because the engine holds only ciphertext, which is why randomized columns support no predicates at all and deterministic columns support equality alone. Secure enclaves extend the model by giving the engine a hardware or software isolated memory region that it cannot read into, where the client driver provisions column encryption keys for the duration of a query. Inside that boundary the enclave can evaluate range comparisons, pattern matching, and index seeks over randomized-encrypted data. The keys and plaintext never leave the enclave, so administrators of the database still cannot observe values. Selecting enclaves rather than downgrading the encryption type is what preserves both the query capability and the confidentiality guarantee.

*Domain (Udemy):* Implement data security and compliance

*My attempt:* Incorrect. Picked: Decrypt the column into a temporary table before running the reporting queries.

#### 163. Udemy Set 4, Q2

**Question**

After a masking rule is applied to a PhoneNumber column, most analysts see masked values as expected, but one analyst who was recently granted SELECT permission still sees complete unmasked numbers. The rule itself is confirmed to be present on the column and no queries have been changed. What is the most likely cause and the appropriate remediation?

**Correct answer:** The analyst is a member of a role holding the UNMASK permission, so that permission should be revoked from the principal or the role.

**Explanation (correct option):** The UNMASK permission causes masking rules to be bypassed for that principal, which produces exactly this symptom. Removing it from the analyst or from the role that carries it restores the masked output.

**Overall explanation:** Masking is evaluated per principal at query time, so an inconsistent result across users points to permissions rather than to the rule definition. The UNMASK permission exists precisely to allow nominated principals to read the underlying values, and it is inherited through role membership as well as granted directly, which makes it easy to acquire unintentionally. Highly privileged principals also see unmasked data, so a recently elevated account produces the same symptom. Diagnosis therefore starts by enumerating the effective permissions of the affected principal rather than by re-examining the mask. It is also worth remembering that masking never changes what is stored, so it complements rather than replaces access controls and encryption.

*Domain (Udemy):* Implement data security and compliance

*My attempt:* Incorrect. Picked: The analyst's client tool caches results, so the cache should be cleared.

#### 174. Udemy Set 4, Q13

**Question**

A table named TransactionData must remain fully queryable by the ReportingGroup for analysis, except that two columns holding a national identifier and an account number must never be returned to that group. All other columns must stay available, and existing queries that select the permitted columns must continue to work. Which approach should be used?

**Correct answer:** Apply column-level security by denying SELECT on the two sensitive columns to the ReportingGroup while leaving table-level SELECT in place.

**Explanation (correct option):** Column-level permissions restrict individual columns while the rest of the table remains readable, which matches the requirement precisely. Queries that select only permitted columns continue to succeed, and those that reference a restricted column are rejected.

**Overall explanation:** Column-level security narrows an existing table grant by denying SELECT on named columns to a specific principal. The table itself remains readable, so analysis that never touches the restricted columns is unaffected and continues to run without modification. When a query does reference a denied column, whether explicitly or through a wildcard projection, the engine rejects the statement rather than silently omitting the column, which makes the restriction unambiguous. This is a genuine access control because the values are never returned, unlike masking, which changes only how a value is rendered while leaving the underlying data intact. Selecting between table-level and column-level restriction based on how much of the table must remain usable is the core judgement here.

*Domain (Udemy):* Implement data security and compliance

*My attempt:* Incorrect. Picked: Create a view that omits the two columns and rely on the group querying the view instead of the table.

#### 179. Udemy Set 4, Q18

**Question**

A SQL database in Microsoft Fabric contains several tables, one of which holds sensitive customer financial records. Only members of the FinanceAnalysts security group may query that table, while all other workspace members must retain access to the remaining tables. The solution must not change database-wide roles and must not create an additional database. What should the data engineer do?

**Correct answer:** Grant SELECT on the sensitive table to the FinanceAnalysts group and deny SELECT on that table to the other principals, leaving permissions on the remaining tables unchanged.

**Explanation (correct option):** Object-level permissions are granted and denied per securable, so SELECT can be controlled on a single table without altering database-level roles or moving data. A DENY overrides any GRANT inherited from a broader role membership, which makes the restriction reliable even when wider read access exists elsewhere in the database.

**Overall explanation:** Access to database objects is layered, and the correct layer depends on how narrow the restriction needs to be. Server-level and database-level roles are coarse and grant access to every object at once, which makes them unsuitable when one table must behave differently from its neighbours. The database engine exposes standard object-level permissions, so SELECT can be granted and denied per table without disturbing anything else in the database. A deny always overrides a grant inherited from elsewhere, which is what makes this reliable even when broader access exists at a higher level. Choosing the narrowest effective control, rather than restructuring the database, is the governance principle being assessed.

*Domain (Udemy):* Implement data security and compliance

*My attempt:* Incorrect. Picked: Move the sensitive table to a separate database and grant the group access there.

#### 182. Udemy Set 4, Q21

**Question**

A healthcare organization stores a PhoneNumber column in a format such as 555-867-5309. Compliance requires that analysts see only the final four digits, with the preceding characters replaced so a value renders as XXX-XXX-5309. The data engineer alters the column to add a mask using the partial function with a prefix length of zero, the padding string XXX-XXX-, and a suffix length of four. What will an analyst who has SELECT permission but no additional privileges see?

**Correct answer:** XXX-XXX-5309, because no leading characters are exposed, the supplied padding is inserted, and the final four characters are revealed.

**Explanation (correct option):** The first argument controls how many leading characters remain visible, and zero means none are exposed. The padding string is then emitted literally and the last four characters of the stored value follow it.

**Overall explanation:** The partial masking function takes three arguments that map directly to the rendered output. The first is the number of characters retained from the start of the value, the second is a literal string emitted in place of everything that is hidden, and the third is the number of characters retained from the end. Setting the prefix count to zero means nothing from the beginning survives, so the visible result is the padding string followed by the requested trailing characters. Because masking is applied at query time and does not alter storage, the same column continues to hold the full value for principals permitted to see it. Reading the three arguments in order is what makes the rendered result predictable.

*Domain (Udemy):* Implement data security and compliance

*My attempt:* Incorrect. Picked: XXXXXXXXXXXX, because the partial function replaces every character with the padding character.

#### Starttest Q4 (starttest.com, ITD version)

**Question**

You have an Azure SQL database for a multitenant application. The application connects by using a shared database user and sets SESSION_CONTEXT(N'TenantID') to the authenticated tenant ID. A table named dbo.Orders contains tenant order rows and includes a TenantID column. The database contains an inline table-valued function named Security.fn_TenantAccessPredicate. The function returns a row only when the supplied tenant ID matches the tenant ID in SESSION_CONTEXT. You need to enforce tenant isolation for dbo.Orders. The solution must meet the following requirements: allow tenants to read, update, and delete only their own rows; prevent tenants from inserting or updating rows for another tenant. Which security policy should you create?

**Options**

- A. A policy that uses only a filter predicate on TenantID.
- B. A policy that uses only block predicates after insert and after update.
- C. A policy that uses a filter predicate on TenantID and block predicates after insert and after update.
- D. A policy that uses a filter predicate on TenantID and block predicates before update and before delete.

**Correct answer:** C

**Rationale (shown on screen):** The correct policy uses a filter predicate to limit rows visible to the current tenant and block predicates after insert and after update to prevent new or changed rows from crossing tenant boundaries. A filter-only policy would not stop inserts for another tenant, and a block-only policy would not restrict which rows are returned by read operations. Using before-update and before-delete block predicates does not meet the insert and update enforcement requirement for tenant ownership.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 2.1 Implement data security and compliance.

#### Starttest Q11 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named DB1 that contains a table named dbo.Patients. The table includes NationalId (a sensitive identifier used for exact-match searches) and BirthDate (a sensitive date displayed only to authorized users). A .NET application uses Microsoft.Data.SqlClient and a managed identity to access DB1. Database administrators manage data in DB1, and a security team manages an Azure Key Vault. You need to encrypt NationalId and BirthDate. The solution must meet the following requirements: support exact-match searches on NationalId; allow the application to insert, query, and decrypt protected values; prevent database administrators from viewing plaintext unless they are granted key access. Which configuration should you implement?

**Options**

- A. Use Always Encrypted, deterministic encryption for NationalId, randomized encryption for BirthDate, Key Vault key access for the application and database administrators, and column encryption in the client.
- B. Use Always Encrypted, randomized encryption for both columns, Key Vault key access for the application, and column encryption in the client.
- C. Use Transparent Data Encryption, a customer-managed key in Key Vault, database access for the application, and no client encryption changes.
- D. Use Always Encrypted, deterministic encryption for NationalId, randomized encryption for BirthDate, Key Vault key access for the application, and column encryption in the client.

**Correct answer:** D

**Rationale (shown on screen):** The correct configuration uses Always Encrypted, deterministic encryption for NationalId, randomized encryption for BirthDate, Azure Key Vault for the column master key, and client-side column encryption support for the application. Deterministic encryption supports exact lookups on NationalId, while randomized encryption is appropriate for BirthDate because it does not need equality search. Randomized encryption on NationalId would not support the required lookups. Transparent Data Encryption protects data at rest but does not prevent database administrators from viewing plaintext through database permissions. Granting database administrators key access breaks the required separation between data access and key access.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 2.1 Implement data security and compliance.

#### Starttest Q12 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.Customers. The dbo schema also contains other tables. A database role named Role1 needs read access to rows in dbo.Customers only. You need to grant the required access. The solution must meet the following requirements: grant the least privilege required to read table rows; avoid granting access to other objects in the dbo schema; avoid granting object-management permissions. What should you grant?

**Options**

- A. SELECT on the dbo schema
- B. SELECT on dbo.Customers
- C. CONTROL on dbo.Customers
- D. VIEW DEFINITION on dbo.Customers

**Correct answer:** B

**Rationale (shown on screen):** The correct permission is SELECT on dbo.Customers because it grants read access to the specific table without extending permissions to other objects. Granting SELECT on the schema would include other tables and views in the schema, CONTROL would grant broader management rights than needed, and VIEW DEFINITION exposes metadata rather than table rows.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 2.1 Implement data security and compliance.

#### Starttest Q53 (second set, on-screen Q53)

**Question**

You have an Azure SQL logical server named Server1 that hosts production databases. New databases are added to Server1 regularly. The security team monitors audit records by using KQL queries and alert rules. You need to configure auditing for Server1. The solution must meet the following requirements: include current and future databases; minimize per-database administration; support query-based alerting. How should you configure auditing? Select the appropriate options in the answer area.

**Answer area (options shown; selections not captured)**

- Policy scope: Database-level auditing; Server-level and database-level auditing; Server-level auditing; Table-level auditing
- Audit destination: Azure Blob Storage; Event Hubs; Log Analytics workspace; Microsoft Purview

**Correct answers (from rationale):** Server-level auditing and Log Analytics workspace.

**Rationale (shown on screen):** The correct configuration uses server-level auditing because it covers databases on the logical server, including databases added later, while minimizing per-database administration. A Log Analytics workspace is the correct destination because the security team needs KQL queries and alert rules over audit records. Database-level auditing would require per-database configuration, using both server-level and database-level auditing is unnecessary, and table-level auditing is not the policy scope for this configuration. Azure Blob Storage and Event Hubs can receive audit logs but do not directly meet the KQL-based alerting requirement, and Microsoft Purview is not the audit destination.

Verify this: the selected dropdown values were not visible in the captured images, so both answers are taken from the rationale. Objective: 2.1 Implement data security and compliance.

#### Starttest Q54 (second set, on-screen Q8)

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

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 76 | examtopics Q28 (Topic 2) | CustomerProfiles masking and RLS statements | Yes, No, Yes as marked | Admin statement looks wrong; verify Later screenshot: Yes; No; Yes. Master Q76 covers this; statement 3 differs from master (master says No) |

## 2. Entra ID, secrets and endpoint authentication

#### 96. Udemy Set 1, Q10

**Question**

A data engineering team at a financial services company is building a Microsoft Fabric solution that exposes analytical data through REST and GraphQL endpoints. The security team requires that all API access be authenticated using OAuth 2.0 tokens issued by Microsoft Entra ID, and that only specific service principals assigned to an approved security group should be permitted to query the endpoints. Additionally, the team must ensure that tokens cannot be reused after expiration and that access can be revoked immediately if a service principal is compromised. Which combination of configurations should the team implement to meet these requirements?

**Correct answer:** Register an application in Microsoft Entra ID, assign the service principals to a security group, configure the Fabric workspace to use that security group for role-based access, and enable continuous access evaluation (CAE) on the Entra ID tenant to enforce near-real-time token revocation.

**Explanation (correct option):** Registering an application in Microsoft Entra ID and assigning service principals to a security group allows centralized, group-based access control that satisfies the requirement for only approved principals to access the endpoints. Enabling continuous access evaluation (CAE) ensures that revocation events—such as disabling a compromised service principal—are enforced within seconds rather than waiting for token expiration, directly meeting the immediate revocation requirement.

**Overall explanation:** Endpoints exposed from Microsoft Fabric authenticate through Microsoft Entra ID, so authorization is expressed by assigning access to a security group rather than to individual service principals. Group-based assignment scales as principals are added and removed and keeps the endpoint configuration stable. Token expiry alone does not satisfy an immediate revocation requirement, because an already-issued token remains valid for the rest of its lifetime. Continuous access evaluation closes that window by allowing the resource to reject a token as soon as a critical event such as a disabled principal is signalled. Combining group-based assignment with continuous access evaluation is what satisfies both the manageability and the revocation requirements.

*Domain (Udemy):* Implement data security and compliance

*My attempt:* Incorrect. Picked: Register an application in Microsoft Entra ID, configure the Fabric REST and GraphQL endpoints to use API keys stored …

#### 152. Udemy Set 3, Q16

**Question**

An Azure Function with a SQL trigger binding has been assigned a system-assigned managed identity, and Microsoft Entra ID authentication is enabled on the target Azure SQL Database. The function still fails to connect. Which action must a database administrator take inside the database?

**Correct answer:** Create a contained database user for the managed identity from the external provider and add it to an appropriate database role.

**Explanation (correct option):** Authentication only succeeds once a principal for the identity exists inside the database itself. Adding that user to a role such as a reader role then supplies the authorization needed to read the monitored table.

**Overall explanation:** Passwordless connectivity has two independent halves, and a failure once the identity exists almost always lies in the second one. Enabling the identity and Entra ID authentication establishes who the caller is, but the database holds no record of that principal and therefore rejects the session. Creating a contained user from the external provider registers the identity inside the database, after which role membership or explicit grants determine what it may do. Least privilege usually means a read role for a source table and a targeted write grant for anything the function updates, rather than broad ownership. Distinguishing resource-level role assignments from in-database authorization is the troubleshooting skill this item targets.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Incorrect. Picked: Restart the database so the new identity is recognized.

#### 162. Udemy Set 4, Q1

**Question**

An Azure DevOps pipeline deploys a SQL Database Project and currently contains a service principal client secret written in plain text in the YAML file, which is committed to the repository. The secret must be removed from source control while the pipeline continues to run unattended. What should be done?

**Correct answer:** Store the secret in Azure Key Vault, link a variable group to that vault, and reference the variable in the pipeline so the value is retrieved at run time.

**Explanation (correct option):** The secret then lives only in the vault, and the pipeline holds a reference rather than a value. Access is granted to the pipeline's service connection identity, which also produces an audit trail of retrievals.

**Overall explanation:** Anything committed to a repository must be assumed to be readable by everyone with access to it, including in the history after a later removal. Azure Key Vault provides a managed store with its own access policies, auditing, and rotation support, which keeps the secret out of the pipeline definition entirely. Linking a variable group to the vault makes the secret available to the pipeline as a variable whose value is fetched when the run starts, so the YAML holds only a name. The identity that the pipeline uses is granted retrieval rights on the specific secrets it needs, which keeps the blast radius small. Rotating the secret afterwards is essential, because a value that was once committed should be treated as compromised.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: Encode the secret using base64 before committing it.

#### Starttest Q9 (starttest.com, ITD version)

**Question**

You have a .NET API named App1 hosted in Azure App Service. App1 uses Microsoft.Data.SqlClient and an App Service connection string named AZURE_SQL_CONNECTIONSTRING to connect to an Azure SQL database named DB1 on a logical server named Server1. Server1 has a Microsoft Entra admin configured. The current connection string contains a SQL username and password. You need to migrate App1 to passwordless authentication. The solution must meet the following requirements: remove secrets from the App Service connection string; minimize manual identity and database-permission configuration. What should you do?

**Options**

- A. Use Service Connector to create the Azure SQL connection by using a system-assigned managed identity.
- B. Enable a system-assigned managed identity for App1 only.
- C. Replace the connection string manually with an Active Directory Default authentication string.
- D. Assign the SQL DB Contributor Azure RBAC role to the App1 managed identity.

**Correct answer:** A

**Rationale (shown on screen):** The correct answer is to use Service Connector because it can create the App Service connection to Azure SQL by using a system-assigned managed identity and automate the related identity, database user, and role assignment steps. Enabling only the managed identity does not complete the database user and permission setup. Manually replacing the connection string removes the password but does not minimize administrative effort because the database access configuration remains manual. Assigning SQL DB Contributor is not sufficient because Azure RBAC for managing the database resource is separate from Azure SQL database authentication and data access.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 2.1 Implement data security and compliance.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 85 | certlibrary Q14 | SqlUsers permissions on SalesAPI (View and Edit only, Viewer role) | No, No, No as marked | Verify |

## 3. Transactions, isolation and blocking

#### 101. Udemy Set 1, Q15

**Question**

A reporting workload in Azure SQL Database runs long analytical queries against tables that a transactional application writes to continuously. The reports must see a stable, committed view of the data for the duration of each query, and they must not block the writers or be blocked by them. Which concurrency setting should be applied?

**Correct answer:** Enable snapshot isolation on the database and run the reporting transactions under SNAPSHOT isolation.

**Explanation (correct option):** Snapshot isolation serves readers from row versions taken at the start of the transaction, so they see a consistent committed state without acquiring shared locks. Writers proceed unimpeded because readers never block them and are never blocked by them.

**Overall explanation:** Mixing a long analytical read with continuous writes is the classic case for row versioning rather than locking. Under snapshot isolation the engine maintains previous row versions in the version store, and a reading transaction is served the versions that were committed at the moment it began. That gives the reader a stable, transactionally consistent view for its whole duration without taking shared locks, so writers are neither blocked nor blocking. The cost is version store space in tempdb and the possibility of update conflicts if the snapshot transaction also writes, which is why it suits read-mostly reporting. Choosing versioning over a stricter locking isolation level is what satisfies both the consistency and the concurrency requirements.

*Domain (Udemy):* Optimize database performance

*My attempt:* Incorrect. Picked: Add a query hint that forces a table lock on each table the report reads.

#### 109. Udemy Set 1, Q23

**Question**

You are a data engineer working with a SQL database in Microsoft Fabric. Users report that a daily report query is taking significantly longer than usual to complete. You investigate and discover that the query is being blocked by a long-running transaction from a data ingestion pipeline that holds locks on several tables. You need to identify the blocking session and terminate it with minimal impact to other active queries. Which dynamic management view (DMV) should you query FIRST to identify the blocking session ID in the database?

**Correct answer:** Query sys.dm_exec_requests and examine the blocking_session_id column to find the session that is blocking the report query.

**Explanation (correct option):** sys.dm_exec_requests contains a blocking_session_id column that directly identifies which session is blocking a given request. Querying this view and filtering for the blocked report query will immediately surface the session ID of the blocking transaction, making it the most direct first step for diagnosing blocking issues.

**Overall explanation:** Diagnosing a blocking chain starts by identifying which session is holding the resource that the waiting session needs. The request-level dynamic management view exposes one row per executing request and includes a column that names the session currently blocking it, which gives the answer directly without joining several views together. From there the blocking session can be inspected to see what it is doing and how long it has been running before any action is taken. Terminating the session releases its locks and allows the waiting queries to proceed, though the work it had performed is rolled back. Starting from the request view rather than the lock or wait views keeps the investigation short and targeted.

*Domain (Udemy):* Optimize database performance

*My attempt:* Incorrect. Picked: Query sys.dm_exec_query_stats and examine the total_elapsed_time column to find the longest-running query and assume it …

#### 117. Udemy Set 2, Q6

**Question**

A data engineering team is developing a SQL database in Microsoft Fabric that processes financial transactions. A long-running reporting query reads account balances multiple times during its execution. Concurrently, other transactions are continuously updating those balances. The team notices that the reporting query returns different balance values for the same account within a single execution, causing inconsistent report totals. The team must use a pessimistic, lock-based isolation level. Which is the least restrictive lock-based transaction isolation level that eliminates the anomaly the team is observing?

**Correct answer:** REPEATABLE READ

**Explanation (correct option):** REPEATABLE READ holds shared locks on every row it reads until the end of the transaction, which prevents another transaction from modifying those rows. That eliminates the non-repeatable read the team observed, and it is the least restrictive lock-based level that does so. It still permits phantom rows, which the scenario does not require preventing.

**Overall explanation:** The scenario describes a non-repeatable read: a transaction reads the same row twice and sees different committed values because another transaction changed it in between. Isolation levels are the control for this, and the correct choice is the least restrictive one that eliminates the specific anomaly observed. READ UNCOMMITTED and READ COMMITTED both allow non-repeatable reads, so neither fixes the problem. REPEATABLE READ holds shared locks for the duration of the transaction, keeping previously read rows stable so a second read returns the same value. SERIALIZABLE would additionally prevent new rows from appearing within a queried range, which addresses phantom reads that the scenario never mentions and restricts concurrency further than necessary. Note that outside the lock-based family, SNAPSHOT isolation solves the same anomaly using row versioning without taking shared locks, and is generally the better choice when writers must not be blocked; the scenario constrains the answer to pessimistic levels specifically so that the ordering of the lock-based levels is what is being tested.

*Domain (Udemy):* Optimize database performance

*My attempt:* Incorrect. Picked: READ UNCOMMITTED

#### Starttest Q13 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that is used by an order-processing application. Read Committed Snapshot Isolation is enabled. Users report that order updates are timing out. While the issue occurs, you find the following session activity: Session 64 is sleeping, has one open transaction, and is not blocked by another session. Sessions 78, 79, and 83 are suspended while waiting on locks held by session 64. Sessions 78, 79, and 83 do not have open transactions. You need to release the locks that are causing the timeouts. The solution must affect the fewest sessions. What should you do?

**Options**

- A. Terminate sessions 78, 79, and 83.
- B. Enable snapshot isolation on Database1.
- C. Terminate session 64.
- D. Rebuild the indexes used by the order updates.

**Correct answer:** C

**Rationale (shown on screen):** The correct action is to terminate session 64 because it is the unblocked head blocker and has an open transaction that is holding locks needed by the suspended sessions. Terminating sessions 78, 79, and 83 affects more sessions and does not release the source locks. Enabling snapshot isolation does not clear locks from the current uncommitted transaction, and rebuilding indexes does not address the active blocking chain.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 2.2 Optimize database performance.

#### Starttest Q14 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1. READ_COMMITTED_SNAPSHOT and snapshot isolation are enabled. A reporting transaction runs multiple aggregate queries while order-processing transactions continue to write data. Users report that one reporting transaction can return totals from different committed states. You need to configure the reporting transaction. The solution must meet the following requirements: return all queries from the same point in time; avoid blocking write transactions; return only committed data. Which transaction isolation level should the application use?

**Options**

- A. SNAPSHOT
- B. READ UNCOMMITTED
- C. SERIALIZABLE
- D. READ COMMITTED

**Correct answer:** A

**Rationale (shown on screen):** The correct isolation level is SNAPSHOT because it provides transaction-level consistency from one point in time while using row versioning to avoid blocking writers. READ COMMITTED with read committed snapshot provides statement-level consistency, not transaction-level consistency across multiple statements. SERIALIZABLE can increase blocking, and READ UNCOMMITTED can return dirty data.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 2.2 Optimize database performance.

#### Starttest Q52 (second set, on-screen Q52)

**Question**

You have an Azure SQL database that contains dbo.Inventory and dbo.OrderLine. The application uses two stored procedures: usp_AllocateOrder updates dbo.Inventory and then updates dbo.OrderLine; usp_CancelOrder updates dbo.OrderLine and then updates dbo.Inventory. Each stored procedure updates both tables in one explicit transaction. Executions sometimes fail with error 1205. You can modify only usp_CancelOrder. You need to reduce deadlock recurrence while preserving the atomic update of both tables. What should you change in usp_CancelOrder?

**Options**

- A. Set the transaction isolation level to SERIALIZABLE.
- B. Update dbo.Inventory before dbo.OrderLine.
- C. Set DEADLOCK_PRIORITY to LOW before the transaction.
- D. Commit the transaction after updating dbo.OrderLine.

**Correct answer:** B

**Rationale (shown on screen):** The correct change is to update dbo.Inventory before dbo.OrderLine in usp_CancelOrder so both procedures access the tables in the same order, which reduces the circular wait condition that causes the deadlock. Setting DEADLOCK_PRIORITY to LOW only makes the procedure more likely to be chosen as the victim, SERIALIZABLE can increase locking and deadlock risk, and committing after the first table update breaks the required atomic update.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 2.2 Optimize database performance.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 86 | certlibrary Q15 | Cause of blocking with an open explicit transaction | An explicit transaction was started but not committed or rolled back |  |
| - | examtopics Q26 | Fabrikam case: transaction isolation for sp_UpdateProcedureForPatient | A: REPEATABLE READ | 62% A vs 38% C community vote |

## 4. Indexes and columnstore

#### 155. Udemy Set 3, Q19

**Question**

You are designing a FactSales table in Azure SQL Database that will hold 500 million rows. Analysts run aggregations over SalesAmount and Quantity that filter on SaleDateKey and group by ProductKey and StoreKey, and these queries scan very large portions of the table. Single-row lookups are not part of the workload, and storage size should be kept as low as practical. Which table design should you implement?

**Correct answer:** Create the table with a clustered columnstore index so data is stored column by column with high compression and batch mode execution.

**Explanation (correct option):** Columnar storage reads only the columns an aggregation touches and compresses repeated values heavily, which addresses both the performance and the size requirement. Batch mode processing then evaluates rows in groups rather than one at a time, which suits large grouped aggregates.

**Overall explanation:** Analytical fact tables are read in a fundamentally different pattern from transactional tables, and the storage format should reflect that. A clustered columnstore index stores each column separately in compressed segments, so a query that aggregates two measures and groups by two keys reads only those columns instead of every byte of every row. Compression ratios are high because column values repeat, which reduces both storage and the volume of data moved during a scan. Batch mode execution then processes rows in groups of up to nine hundred, cutting per-row overhead for aggregation and filtering. Rowstore structures remain the right choice for selective single-row access, which this workload explicitly does not require.

*Domain (Udemy):* Design and implement database objects

*My attempt:* Incorrect. Picked: Partition the table by StoreKey and leave it as rowstore.

#### 175. Udemy Set 4, Q14

**Question**

A fact table in SQL Server uses a clustered columnstore index and is loaded by frequent small batches of a few thousand rows each. Query performance has degraded over several months, and inspection shows a very large number of open delta rowgroups and many compressed rowgroups holding far fewer rows than the maximum. Which maintenance action addresses this?

**Correct answer:** Reorganize the columnstore index so that open delta rowgroups are compressed and undersized rowgroups are merged.

**Explanation (correct option):** Reorganizing forces open rowgroups into the compressed store and combines small compressed rowgroups into fuller ones. Larger, fuller rowgroups restore the segment elimination and batch mode efficiency that make columnstore fast.

**Overall explanation:** Columnstore performance depends on rows being organized into large compressed rowgroups, because segment elimination and batch mode processing both operate at that granularity. Small trickle loads bypass direct compression and accumulate in delta rowgroups, and even once compressed they can leave many rowgroups far below the target row count. The result is a scan that opens far more segments than necessary and gains little from compression, which shows up as steadily worsening query time. Reorganizing the index compresses open delta rowgroups and merges undersized compressed ones, restoring the structure the engine expects. Increasing load batch size prevents recurrence and is a sensible complement, but it does not repair rowgroups that already exist.

*Domain (Udemy):* Optimize database performance

*My attempt:* Correct.

#### Starttest Q34 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.EventLog. The table has 600 million rows, a clustered rowstore primary key on EventID, and an EventPayload column of the xml data type. A dashboard query scans approximately 120 million rows and calculates COUNT_BIG(*) and AVG(DurationMs) by CustomerID, Severity, and day. The query does not reference EventID or EventPayload. You need to improve the performance of the dashboard query. The solution must meet the following requirements: preserve single-row lookups by EventID; support large aggregate scans; avoid indexing the EventPayload column; minimize application changes. Which index should you create?

**Options**

- A. A clustered columnstore index on dbo.EventLog
- B. A nonclustered columnstore index on CreatedAt, CustomerID, Severity, and DurationMs
- C. A nonclustered rowstore index on CreatedAt, CustomerID, and Severity that includes DurationMs
- D. A clustered rowstore index on CreatedAt and EventID

**Correct answer:** B

**Rationale (shown on screen):** The correct answer is a nonclustered columnstore index on the analytical columns because the query scans a large portion of the table and performs aggregations, while preserving the existing clustered rowstore primary key for EventID lookups. It also avoids the xml column because a nonclustered columnstore index can include only selected columns. A clustered columnstore index would replace the existing rowstore storage and include all supported table columns, which conflicts with the rowstore lookup requirement. A nonclustered rowstore index is less suitable for a very large aggregate scan, and a clustered rowstore index would change the table's primary access path without providing the same columnstore benefit.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 1.1 Design and implement database objects.

#### Starttest Q59 (second set, on-screen Q15)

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

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 75 | examtopics Q27 (Topic 2) | Telemetry table statements: partitioning, JSON property querying, heading filter uses the JSON index | No, Yes, Yes as marked | Heading statement looks wrong; verify Later screenshot: Partitioning No; JSON properties Yes; heading index Yes. Master Q75 covers this; the screen shows heading = Yes (master says Verify this) |
| 78 | examtopics Q30 (Topic 2) | Slow dashboard query on VehicleHealthSummary | Nonclustered index on FleetId including LastUpdatedUtc, EngineStatus, BatteryHealth (100% vote) | Later screenshot: B: nonclustered index on FleetId including LastUpdatedUtc, EngineStatus, BatteryHealth. 100% community vote; new |
| - | examtopics Q15 | Logs severity index (drag-drop) | ADD severity AS JSON_VALUE([log], '$.severity') PERSISTED; INCLUDE (LogId, LogDateTime, [log]) | Full block needed |
| - | examtopics Q19 | Index types for SalesDB Orders (drag-drop) | NRT analytics: nonclustered columnstore on an existing rowstore table; read time: filtered nonclustered index with WHERE; active=1 only: filtered nonclustered index with WHERE | Check placements in full |
| - | examtopics Q20 | Index types for Sales and Products | Sales: clustered columnstore index; Products: nonclustered rowstore index | Full block needed |

## 5. Partitioning

#### 166. Udemy Set 4, Q5

**Question**

An architect is designing partitioning for a large transaction table in SQL Server that will also carry a clustered index and two nonclustered indexes. Monthly data must be removed by switching out the oldest partition as a metadata-only operation. What must be true of the indexes for the switch to succeed?

**Correct answer:** Every index must be partitioned on the same column using the same partition function and scheme as the table, so the indexes are aligned.

**Explanation (correct option):** A partition switch is a metadata operation only when the source and target share an identical physical layout, which requires every index to be aligned with the table. An unaligned index has no single partition to move, so the engine rejects the switch.

**Overall explanation:** Sliding window archiving depends on the switch operation being a metadata change rather than a data movement, which is what makes removing a month of data nearly instantaneous regardless of its size. That guarantee holds only when the structures involved are physically identical in layout, so every index on the table must be built on the same partition scheme and partitioning column as the table itself. Such indexes are described as aligned, and alignment means each index partition corresponds exactly to one table partition that can be detached as a unit. An unaligned index spans partition boundaries, so there is no single unit to move and the engine refuses the operation. Designing for alignment from the outset, including ensuring the partitioning column is part of any unique index key, avoids an expensive rebuild later.

*Domain (Udemy):* Design and implement database objects

*My attempt:* Incorrect. Picked: The nonclustered indexes must be dropped before each switch and recreated afterwards.

#### 180. Udemy Set 4, Q19

**Question**

A five hundred million row transaction table in Azure SQL Database is partitioned by a partition function on the transaction date column. Analysts filter almost every query on a date range, but execution plans show that all partitions are being read. Investigation reveals the queries filter on an expression that wraps the partitioning column in a date conversion function. What should be changed?

**Correct answer:** Rewrite the predicate so the partitioning column is compared directly to a date range rather than being wrapped in a function.

**Explanation (correct option):** Partition elimination requires the optimizer to relate the predicate to the partitioning column, which a function applied to that column prevents. Expressing the filter as a range comparison on the bare column allows the optimizer to discard the partitions that cannot contain matching rows.

**Overall explanation:** Partitioning improves query performance only when the optimizer can prove that a partition cannot contain qualifying rows, which is what partition elimination does. That proof requires the filter predicate to reference the partitioning column in a form the optimizer can compare against the boundary values. Wrapping the column in a conversion or other function makes the predicate non-sargable, so the optimizer loses the relationship and must read every partition. Rewriting the filter as a half-open range comparison against the bare column restores elimination and, in the same stroke, allows index seeks that the function was also preventing. The same reasoning explains why a computed column or a redesigned partitioning key is sometimes needed when the natural query predicate cannot be expressed against the stored column directly.

*Domain (Udemy):* Optimize database performance

*My attempt:* Incorrect. Picked: Remove partitioning from the table and rely on a nonclustered index on the date column.

#### Starttest Q5 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named Sales.Orders. The table has 1.8 TB of order data. Most reports filter by OrderDate. Customer service queries filter by CustomerID only after a date range is selected. Data older than 36 months is archived at the end of each month. You need to recommend a partitioning and indexing configuration before loading three more years of data. The solution must meet the following requirements: support partition elimination for reports; support monthly archival by partition switching; minimize administrative complexity. Which configuration should you recommend?

**Options**

- A. Use daily OrderDate partitions on PRIMARY, include OrderDate in the clustered key, and create aligned nonclustered indexes.
- B. Use monthly CustomerID partitions on PRIMARY, include CustomerID in the clustered key, and create aligned nonclustered indexes.
- C. Use monthly OrderDate partitions on PRIMARY, include OrderDate in the clustered key, and create aligned nonclustered indexes.
- D. Keep the table unpartitioned, create nonclustered indexes on OrderDate and CustomerID, and archive rows by using batch deletes.
- E. Use monthly OrderDate partitions on PRIMARY, include OrderDate in the clustered key, and create nonaligned nonclustered indexes.

**Correct answer:** C

**Rationale (shown on screen):** The correct configuration uses monthly OrderDate partitions on PRIMARY, includes OrderDate in the clustered key, and uses aligned nonclustered indexes because the dominant query and archival patterns are date-based. Partitioning by CustomerID does not support date-based elimination or monthly archival, daily partitions add unnecessary administrative overhead, nonaligned indexes reduce the benefits of partition switching, and batch deletes do not provide partition elimination or efficient archival.

Screen result: A, B, D and E marked incorrect; C marked correct. Objective: 2.2 Optimize database performance.

#### Starttest Q25 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.Orders. The table is partitioned monthly by OrderDate and uses a partition scheme named PS_OrderDate. Customer service queries filter to one month, search for orders for one customer, and return OrderAmount and OrderStatus. You need to create a nonclustered rowstore index for the queries. The solution must meet the following requirements: keep the index aligned to the existing table partitions; support customer lookups after partition elimination; avoid adding unnecessary columns to the index key. How should you complete the T-SQL statement? Select the appropriate options in the answer area. Each correct selection is worth one point.

**Answer area (partial)**

CREATE NONCLUSTERED INDEX IX_Orders_Cust... ON dbo.Orders ( [key column dropdown] ) INCLUDE (OrderAmount, OrderStatus) ON [partition dropdown]

- Key column: CustomerID (per the rationale; the selected dropdown value was not visible)
- Partition clause: PS_OrderDate(OrderDate) (per the rationale; the selected dropdown value was not visible)

**Rationale (shown on screen):** The correct completion uses CustomerID as the nonclustered index key because the query searches for a specific customer after the monthly partition is selected, and it places the index on PS_OrderDate(OrderDate) to align the index with the table's existing monthly partitions. The returned columns are already included as nonkey columns, so they should not be added as key columns. The other key choices either are returned columns or do not support the customer lookup pattern, and the other storage choices either use the wrong partitioning column, a different partition scheme, or no partition scheme alignment.

Verify this: the screens show the dropdown options and the rationale, but the selected values in the answer area were cut off, so both answers are taken from the rationale. Objective: 1.1 Design and implement database objects.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| - | examtopics Q23 | Partition function by year on datetime2 | AS RANGE RIGHT; FOR VALUES ('2020-01-01 00:00:00', '2021-01-01 00:00:00') | Key revealed |
| - | starttest second set, on-screen Q46 | Sales.Orders RANGE RIGHT partitioning, partition switching and aligned indexes (not a confirmed repeat of Starttest Q5) | D: monthly OrderDate partitions, clustered primary key on (OrderID, OrderDate), aligned IX_Orders_Customer index | Question and options not transcribed |

## 6. Monitoring and performance analysis

#### 130. Udemy Set 2, Q19

**Question**

A data engineering team at a financial services company uses Azure SQL Database to support a critical reporting application. The team needs to monitor the following requirements:- Track slow-running queries that exceed a 5-second execution threshold- Correlate database performance issues with application-layer exceptions- Retain diagnostic data for 90 days for compliance auditing Which Azure Monitor configuration should the team implement to meet all three requirements?

**Correct answer:** Enable Azure SQL Database diagnostic settings to send metrics and logs to a Log Analytics workspace. Configure Application Insights to instrument the reporting application and link it to the same Log Analytics workspace using Azure Monitor Logs. Set the Log Analytics workspace data retention to 90 days.

**Explanation (correct option):** Sending Azure SQL Database diagnostics (including QueryStoreRuntimeStatistics) to a Log Analytics workspace enables KQL-based queries to identify slow-running queries exceeding 5 seconds. Linking Application Insights to the same Log Analytics workspace via Azure Monitor Logs (workspace-based Application Insights) allows cross-resource correlation of database performance data with application exceptions in a single interface, and the workspace retention can be set to 90 days to satisfy the compliance requirement.

**Overall explanation:** Correlating database behaviour with application behaviour requires the telemetry from both to land in the same place. Routing the database's diagnostic logs, including its query runtime statistics, into a Log Analytics workspace makes them queryable with the same language used for application telemetry. Connecting the application monitoring resource to that same workspace means a single query can join a slow statement to the exception the application raised at that moment. The threshold for what counts as slow is then applied in the query or in an alert rule rather than being fixed at collection time, which keeps the raw data available for other investigations. Retention is configured once at the workspace level, which is how a multi-month compliance requirement is satisfied without additional export processes.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Incorrect. Picked: Enable Azure SQL Database diagnostic settings to send logs to Azure Event Hubs. Configure Application Insights to send …

#### 138. Udemy Set 3, Q2

**Question**

During a business-critical reporting window, users report that dashboards backed by a SQL database in Microsoft Fabric have stopped returning. A data engineer needs to see which requests are currently executing or queued right now, how long each has been running, and which of them are consuming the most resources, so that a single offending request can be identified while the incident is still in progress. Which approach should the engineer take?

**Correct answer:** Open the Performance Dashboard for the SQL database in Fabric from the Performance summary button in the query editor, and review its current queries and blocking queries views to see what is running, for how long, and which requests are consuming the most resources.

**Explanation (correct option):** Microsoft Learn documents the Performance Dashboard as the built-in monitoring surface for a SQL database in Microsoft Fabric, opened from the Performance summary button in the query editor or from the item's context menu. It gives a one-stop view of the performance status of the database with query-level analysis and identification, including current blocking queries with session ID, blocking session ID and request status, which is what allows a single offending request to be isolated while an incident is still in progress.

**Overall explanation:** Live incident response and historical regression analysis need different instrumentation, and confusing the two wastes time during an outage. For a SQL database in Microsoft Fabric, Microsoft Learn documents the Performance Dashboard, reached from the Performance summary button in the query editor or from the item's context menu, as the built-in view of the database's performance status with query-level analysis, including currently blocking queries with session ID, blocking session ID and request status. The same live information is available by querying the dynamic management views that Fabric SQL database shares with Azure SQL Database, such as sys.dm_exec_requests. Query Store, by contrast, aggregates completed executions into intervals and is built for comparing performance across days rather than observing the present second. Resource health and activity logs operate at a coarser grain and describe platform availability rather than individual requests. Note that Query Performance Insight is an Azure SQL Database portal feature and is not the Fabric surface for this task.

*Domain (Udemy):* Optimize database performance

*My attempt:* Incorrect. Picked: Export the server activity log and analyse it offline.

#### 159. Udemy Set 3, Q23

**Question**

A data engineer is investigating a sales aggregation query that has grown steadily slower over the past week. The engineer needs to determine whether the query is now running under a different execution plan than before, and to compare its recent average duration and CPU time against the values recorded when it was performing well, without building any custom collection. Which feature should the engineer use?

**Correct answer:** Use Query Store and review its regressed queries view to compare plans and runtime statistics across the period.

**Explanation (correct option):** Query Store persists query texts, the plans chosen for them, and aggregated runtime statistics over configurable time intervals. Its regressed queries view surfaces exactly the case where a query has more than one plan and the recent plan performs worse than an earlier one.

**Overall explanation:** Diagnosing a gradual slowdown requires history, which is what separates Query Store from live plan inspection. Query Store captures each distinct query, every plan the optimizer has produced for it, and aggregated runtime metrics such as duration, CPU time, logical reads, and execution count bucketed into time intervals. Because that history is retained automatically, a query that has acquired a second, slower plan can be identified without any bespoke logging. The regressed queries view ranks queries by how much a recent plan has degraded relative to an earlier one, which points directly at plan choice as the cause. Once the better plan is identified it can be forced, making Query Store both the diagnostic and the remediation path.

*Domain (Udemy):* Optimize database performance

*My attempt:* Incorrect. Picked: Rebuild statistics on the underlying tables and rerun the query.

#### Starttest Q6 (starttest.com, ITD version)

**Question**

You have a web API named App1 that uses an Azure SQL database named Database1. You have an existing Log Analytics workspace named Workspace1 and an existing storage account named Storage1. You need to configure Application Insights monitoring for App1. The solution must meet the following requirements: store Application Insights telemetry in Workspace1; export request logs and metrics to Storage1. Which configurations should you use? Drag each configuration to the correct target. Each configuration may be used once, more than once, or not at all. Configurations: AppInsights1 to Storage1; Classic AppInsights1; Database1 to Storage1; Storage1 to Workspace1; Workspace-based AppInsights1; Workspace1 to Storage1.

**Answer area (targets)**

- Application Insights resource: Workspace-based AppInsights1
- Diagnostic setting (export to Storage1): AppInsights1 to Storage1

**Rationale (shown on screen):** The correct configuration is workspace-based AppInsights1 because Application Insights telemetry must be stored in Workspace1. The diagnostic setting must be scoped to AppInsights1 and sent to Storage1 to export request logs and metrics from the monitored resource. Classic Application Insights does not meet the workspace-based requirement, and diagnostic settings scoped to the workspace, storage account, or database target the wrong resource for exporting Application Insights telemetry.

Verify this: the second drop zone was not visible in the screenshots, and its answer is taken from the rationale. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q17 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that has Query Store enabled. Database1 supports a web application that issues many short SELECT statements for each page request. During peak periods, CPU and I/O utilization are low, but page latency is high. You need to use Query Performance Insight to identify queries that contribute to excessive database round trips during the past week. How should you configure Query Performance Insight? Select the appropriate options in the answer area. Each correct selection is worth one point.

**Answer area (options and answers)**

- View: Custom (options shown: Custom; Long Running Queries; Resource Consuming Queries)
- Metric: Execution count (options shown: CPU; Data IO; Duration; Execution count)

**Rationale (shown on screen):** The correct configuration uses the Custom view and the Execution count metric because the problem is frequent short queries that create excessive round trips, not high CPU, high I/O, or long-running queries. Resource Consuming Queries is not the best fit because it focuses on resource usage, Long Running Queries targets duration-heavy workloads, and CPU, Duration, and Data IO do not directly identify chatty queries.

Verify this: the screens show the dropdown options, but the final selected values were not visible, so both answers are taken from the rationale. Objective: 2.2 Optimize database performance.

#### Starttest Q51 (second set, on-screen Q51)

**Question**

You have an Azure SQL database named Database1. Query Store is enabled. A new application version was deployed on Tuesday. On Thursday, users report that the order history page is slower than before the deployment. You need to use performance history to evaluate the change. The solution must meet the following requirements: find queries whose average duration regressed after the deployment; review CPU, duration, and execution count trends in the Azure portal. Which features should you use? Drag each feature to the correct requirement. Each feature may be used once, more than once, or not at all.

**Features:** Queries With High Variation; Query Performance Insight; Query Wait Statistics; Regressed Queries; Top Resource Consuming Queries.

**Answer area (targets)**

- Find regressed queries: Regressed Queries
- Review portal runtime trends: Query Performance Insight

**Rationale (shown on screen):** The correct feature for finding affected queries is Regressed Queries because it compares runtime metrics across time windows and identifies queries whose duration or other metrics became worse after a change. Query Performance Insight is the correct feature for reviewing CPU, duration, and execution count trends in the Azure portal. Top Resource Consuming Queries identifies high-usage queries but does not specifically identify regressions, Queries With High Variation surfaces fluctuating performance, and Query Wait Statistics groups waits rather than showing the required portal trends.

Verify this: the drop zones were not visible in the screenshots, so both answers are taken from the rationale. Objective: 2.2 Optimize database performance.


## 7. Service tiers and migration

#### Starttest Q56 (second set, on-screen Q10)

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


## 8. Database projects, CI/CD and deployment

#### 87. Udemy Set 1, Q1

**Question**

A data engineering team maintains a SQL Database Project in Azure DevOps for their SQL database in Microsoft Fabric. A developer has added a new column CustomerSegment NVARCHAR(50) NOT NULL to the dbo.Customers table in the project's .sql schema file. The team uses a CI/CD pipeline with the sqlpackage command-line tool to deploy changes. During the deployment to the production database, the pipeline fails with an error indicating a data loss risk because the existing table contains rows and the new column has no default value. Which change should the developer make to resolve this deployment failure while following recommended practices for SQL Database Projects?

**Correct answer:** Change the column definition in the .sql schema file to CustomerSegment NVARCHAR(50) NOT NULL DEFAULT ('Unassigned') and add a post-deployment script to update existing rows if needed.

**Explanation (correct option):** Adding a DEFAULT constraint to the column definition allows the sqlpackage command-line tool to add the new NOT NULL column to an existing table that already contains rows, because SQL Server will use the default value to populate the new column for all existing records. This approach follows recommended SQL Database Project practices by keeping the schema definition accurate in the .sql file while using a post-deployment script to handle any custom data migration logic.

**Overall explanation:** A declarative deployment fails when it cannot make a change without risking existing rows, and adding a non-nullable column to a populated table is the classic case. The engine has no value to place in the new column for rows that already exist, so the deployment is blocked rather than silently inserting nulls. Declaring a default alongside the not null constraint in the project's object definition resolves this, because the default supplies a value for every existing row as the column is added. Keeping that declaration in the schema file rather than in an ad hoc script preserves the declarative model, so the same result occurs in every environment. A post-deployment script can then apply more nuanced values where a single default is not sufficient.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: Change the column definition in the .sql schema file to CustomerSegment NVARCHAR(50) NULL and add a pre-deployment …

#### 92. Udemy Set 1, Q6

**Question**

You are a data engineer at a financial services company. Your team is migrating database development workflows to use SQL Database Projects in Microsoft Fabric. A junior developer has created a new SDK-style SQL Database Project and added several table definitions. Before publishing to the Fabric workspace, the developer needs to validate that the project compiles without errors and produces the correct deployment artifact. Which command should the developer run from the project directory to build the SDK-style SQL Database Project and generate the deployment artifact?

**Correct answer:** dotnet build

**Explanation (correct option):** SDK-style SQL Database Projects leverage the .NET SDK build system, so dotnet build is the correct command to compile the project, validate the SQL object definitions, and generate the .dacpac deployment artifact in the bin/Debug or bin/Release output folder. This is the standard build command for SDK-style projects and aligns with modern .NET tooling used in CI/CD pipelines.

**Overall explanation:** SDK-style database projects build with the standard .NET tooling, which is what makes them portable across build agents and operating systems. Running the build command compiles every object script, resolves references between objects, and fails the build when a reference cannot be satisfied, which catches a large class of errors before deployment. The output is a data-tier application package that represents the desired state of the database at that commit. Deployment is a separate action performed later by the packaging command-line tool against a target connection, using the package the build produced. Keeping build and publish as distinct steps is what allows a single validated artifact to flow through multiple environments.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: msbuild /t:Deploy /p:TargetDatabaseName=MyDatabase

#### 99. Udemy Set 1, Q13

**Question**

You are a data engineer at a retail company managing a SQL Database Project in Azure DevOps. Your team needs to maintain a reference table called dbo.ProductCategories that contains a fixed set of category values (e.g., Electronics, Clothing, Furniture). This data must be consistently deployed across Development, Staging, and Production environments as part of your CI/CD pipeline, and any changes to the category values must be tracked in source control. Which approach should you use to manage this reference data within the SQL Database Project?

**Correct answer:** Create a post-deployment script (PostDeploymentScript.sql) that uses MERGE statements to insert or update the reference data, and include this script in the SQL Database Project so it is committed to source control alongside the schema objects.

**Explanation (correct option):** Post-deployment scripts in a SQL Database Project are specifically designed to handle data operations such as seeding reference or static data. By using a MERGE statement inside a PostDeploymentScript.sql file that is part of the project, the data is version-controlled in source control alongside schema objects and is automatically executed at the end of every deployment, ensuring consistency across all environments.

**Overall explanation:** Reference data that must exist identically in every environment belongs in the project alongside the schema, not in a manual script run by hand. Database projects support a post-deployment script that runs after the schema has been applied, which is where seed and lookup data is placed. Writing the seeding logic as a merge makes the script idempotent, so a repeated deployment converges on the intended set of rows instead of inserting duplicates or failing. Because the script is a file in the project, changes to the reference values move through pull requests and carry the same review history as any schema change. This keeps development, staging, and production consistent with no manual intervention.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Correct.

#### 102. Udemy Set 1, Q16

**Question**

A data engineering team is building a CI/CD pipeline for a SQL Database Project in Azure DevOps. The project contains stored procedures, views, and table definitions. The team wants to implement a testing strategy that validates individual stored procedures in isolation, using mock data and without deploying to a shared environment. They also want to ensure that after a full deployment to a staging environment, the integrated components work together correctly before promoting to production. Which combination of testing approaches should the team implement to meet both requirements?

**Correct answer:** Use tSQLt unit tests executed during the build stage against a LocalDB or containerized SQL instance to test stored procedures in isolation, and use post-deployment integration tests executed against the staging environment to validate end-to-end data flows.

**Explanation (correct option):** A dedicated unit testing framework supports fake tables and mock objects, which isolates a single procedure from shared state during the build stage. Running integration tests afterwards against a deployed staging environment then validates that the objects work together, which satisfies both stated requirements.

**Overall explanation:** A layered testing strategy separates fast, isolated verification from slower, environment-wide verification. Unit tests for database objects run during the build stage against a lightweight local or containerized instance, using a framework that can substitute fake tables and mock dependencies so a single procedure is exercised without any shared state. Integration tests run after the package has been deployed to a staging environment that mirrors production, confirming that procedures, views, and tables behave correctly together and against realistic data volumes. Running unit tests against production or replacing structured tests with manual queries breaks the isolation and repeatability that a pipeline depends on. Placing each test type at the stage where it gives the fastest useful signal is the pattern being assessed.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: Use Azure Logic Apps runs as unit tests against the development environment to test stored procedures in isolation, and …

#### 112. Udemy Set 2, Q1

**Question**

A data engineering team maintains a SQL Database Project in Azure DevOps to manage schema changes for a Microsoft Fabric SQL database. A developer has added a new table called SalesMetrics to the project and modified an existing stored procedure. The team uses a CI/CD pipeline to deploy changes. After committing the changes to the main branch, the pipeline runs successfully, but the developer notices that the SalesMetrics table does not exist in the target database after deployment. Which action should the developer take to resolve this issue?

**Correct answer:** Verify that the .sql file defining the SalesMetrics table is included in the SQL Database Project (.sqlproj) file and that the build output includes the table definition before redeploying.

**Explanation (correct option):** If a new .sql file is created in the project folder but not properly included in the .sqlproj file, the build will not compile that object, and the DACPAC will not contain the table definition. Verifying that the file is referenced in the project and that the DACPAC build output includes SalesMetrics directly addresses the root cause of the missing table after a successful pipeline run.

**Overall explanation:** A declarative project deploys exactly what its compiled package contains, so an object missing after a successful run almost always means it was never compiled. Every database object is represented by a file, and that file must be included in the project so the build picks it up; a file added to the folder but not to the project is silently ignored. Confirming inclusion and then inspecting the build output verifies that the object is present before another deployment is attempted. This also explains why the pipeline reported success: nothing failed, because from the package's point of view the object did not exist. Treating the package rather than the source folder as the source of truth for what will deploy avoids this class of surprise.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: Add a post-deployment script to the SQL Database Project that explicitly runs a CREATE TABLE statement for SalesMetrics …

#### 121. Udemy Set 2, Q10

**Question**

You are a data engineer at a financial services company. Your team is migrating database development workflows to use SQL Database Projects in Visual Studio Code with the SQL Database Projects extension. You need to create a new SQL Database Project that supports modern .NET SDK-style project files, allows cross-platform builds without requiring a full SQL Server installation, and integrates with your Azure DevOps CI/CD pipeline. When you initialize the project, which project file format should you select to meet these requirements?

**Correct answer:** An SDK-style .sqlproj file that references the Microsoft.Build.Sql SDK in the project header, enabling NuGet-based dependency management and cross-platform MSBuild support.

**Explanation (correct option):** The SDK-style .sqlproj file references the Microsoft.Build.Sql SDK in the project header (e.g., &lt;Project Sdk="Microsoft.Build.Sql/x.x.x"&gt;), which enables NuGet-based package management, cross-platform MSBuild builds, and seamless integration with Azure DevOps pipelines without requiring a local SQL Server or Visual Studio installation. This is the recommended modern format for SQL Database Projects and is explicitly supported in both Visual Studio Code with the SQL Database Projects extension and VS Code.

**Overall explanation:** SDK-style database projects declare a build SDK in the project header, which shifts dependency resolution to package references instead of locally installed developer tooling. That change is what makes the project buildable on Linux, macOS, or Windows agents using the standard command-line tooling, with no database engine installed on the agent. The format also supports package references to other projects or shared schemas, which helps when several databases share common object definitions. Continuous integration pipelines benefit directly, because a build agent needs only the runtime and the referenced packages to compile the project and produce a deployment package. This is the current recommended format for new database projects and the one to select when cross-platform builds are a requirement.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: A legacy-style .sqlproj file that references Microsoft.Data.Tools.Schema.Sql targets from a locally installed SQL …

#### 123. Udemy Set 2, Q12

**Question**

A data engineering team uses a SQL Database Project in Azure DevOps to manage schema changes for their Azure SQL Database. A junior engineer recently connected directly to the production database and added a new index and modified a stored procedure without updating the SQL Database Project source files. The team lead wants to identify these out-of-band changes before the next CI/CD pipeline deployment overwrites them. Which sqlpackage action should the team lead run against the production database to specifically identify changes made directly to the database that are not reflected in the SQL Database Project?

**Correct answer:** Run sqlpackage /Action:DriftReport targeting the production database to generate an XML report that lists schema objects modified directly in the database since the last deployment, without making any changes to the database.

**Explanation (correct option):** sqlpackage /Action:DriftReport is specifically designed to detect schema drift — it compares the registered schema baseline (from the last deployment) against the current state of the target database and produces an XML report of changes made directly to the database outside of the deployment pipeline. It does not alter the database and is the purpose-built tool for this exact scenario.

**Overall explanation:** Schema drift is the divergence between what a project declares and what a target database actually contains, and it arises whenever someone changes the database directly. Deploying over drift silently discards those changes, so a team needs to detect and review them before the next release runs. The packaging tool provides a dedicated drift report action that compares the current database state against the snapshot recorded at the last registered deployment and outputs the differences. Reviewing that report lets the team decide which changes to bring back into the project and which to discard deliberately. Running it as a routine step before deployment turns an invisible risk into a reviewable artifact.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: Run sqlpackage /Action:Extract targeting the production database to create a DACPAC file, then manually diff the …

#### 149. Udemy Set 3, Q13

**Question**

A SQL Database Project for a Microsoft Fabric SQL database is already committed to Azure Repos and reviewed through pull requests. The team now wants a continuous integration pipeline that verifies every pull request compiles and that publishes a versioned artifact which the release stage can later deploy without rebuilding. Which pipeline configuration meets these goals?

**Correct answer:** Build the project so that it produces a data-tier application package, then publish that package as a pipeline artifact for the release stage to consume.

**Explanation (correct option):** Building the project compiles every object script and fails the run if references or syntax are invalid, which is the verification the team wants. Publishing the resulting package as an artifact lets the deployment stage apply exactly the version that was validated.

**Overall explanation:** Continuous integration for a declarative database project has two jobs: prove the schema compiles and produce something immutable for later stages to deploy. The build step resolves every reference across tables, views, and procedures and fails fast when an object depends on something that no longer exists, which catches a large class of errors before review completes. The output is a data-tier application package that represents the desired state of the database at that commit. Publishing it as a pipeline artifact separates build from release, so the same validated package flows through staging and production without being recompiled from possibly changed source. This build-once, deploy-many pattern is the recommended shape for database delivery.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: Trigger the pipeline only on a schedule and deploy directly from the source folder.

#### 177. Udemy Set 4, Q16

**Question**

The same team now needs a control on the deployment side: after the continuous integration build produces a validated artifact, the stage that deploys to the production database must not execute until a named release manager approves it, and the identity used for that deployment must be scoped to production only. Which Azure DevOps configuration should be used?

**Correct answer:** Define a pipeline environment representing production, add an approval check naming the release manager, and target the deployment job at that environment using a service connection scoped to production.

**Explanation (correct option):** Approval checks are evaluated when a job targets the environment, so the run pauses until the named approver responds. Scoping the service connection to production keeps the deployment credentials separate from those used by lower environments.

**Overall explanation:** Source control policies and deployment gates protect different boundaries and are configured in different places. Once a change has merged and a build has produced an artifact, the remaining risk is where that artifact is applied, which is what pipeline environments are designed to represent. Attaching an approval check to the environment causes any job targeting it to pause and notify the nominated approvers, and the run resumes only after a response is recorded, giving an auditable trail of who authorized the release. Additional checks such as business hours windows or required templates can be layered onto the same environment. Pairing the environment with a service connection whose permissions cover only production also keeps a compromised lower-environment credential from reaching the production database.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: Insert a manual script step in the pipeline that waits for a keypress on the agent.

#### Starttest Q18 (starttest.com, ITD version)

**Question**

You have a SQL database project in Visual Studio and an SSDT SQL Server unit test project. A generated C# test method named Test1 executes a stored procedure named dbo.Procedure1. The stored procedure raises an exception with severity 16 and state 1 for the tested input. The current unit test fails when the exception is raised. You need to configure the unit test to pass only when the expected database exception occurs. What should you do?

**Options**

- A. Add a Scalar Value test condition to Test1.
- B. Add an ExpectedSqlException attribute to Test1.
- C. Add a post-test script to Test1.
- D. Add a Row Count test condition to Test1.

**Correct answer:** B

**Rationale (shown on screen):** The correct action is to add an ExpectedSqlException attribute because the test should pass only when the stored procedure raises the expected SQL exception. Scalar Value and Row Count test conditions validate returned results, not expected exceptions, and a post-test script runs after the test action rather than defining the expected failure condition.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 2.3 Implement CI/CD by using SQL Database Projects.

#### Starttest Q57 (second set, on-screen Q11)

**Question**

You have a GitHub Actions workflow that builds a SQL Database Project named Project1.sqlproj and produces Project1.dacpac. The repository contains: a C# database test project named TestProject1.csproj; a secret named TEST_SQL_CONNECTION_STRING for a dedicated Azure SQL test database. You need to validate database changes before promotion. The solution must meet the following requirements: deploy the latest .dacpac to the test database before tests run; run the C# database tests in the workflow; stop the workflow when a database test fails. Which actions should the workflow perform? Drag the appropriate actions to the correct targets. Each action may be used once, more than once, or not at all.

**Actions:** dotnet build; dotnet publish; dotnet test; sqlcmd input; sqlpackage Extract; sqlpackage Publish.

**Answer area (targets)**

- Deploy database project: sqlpackage Publish
- Run integration tests: dotnet test

**Rationale (shown on screen):** The workflow should use sqlpackage Publish to deploy the built .dacpac to the test database and then use dotnet test to run the C# database test project. dotnet build builds the project but does not deploy the artifact, dotnet publish packages an application instead of running tests, sqlpackage Extract creates a package from an existing database, and sqlcmd input does not deploy a .dacpac or run the test project.

Verify this: the drop zones were not visible in the screenshots, so both answers are taken from the rationale. Objective: 2.3 Implement CI/CD by using SQL Database Projects.

#### Starttest Q60 (second set, on-screen Q17)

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


## 9. Source control, branches and pull requests

#### 128. Udemy Set 2, Q17

**Question**

A data engineering team is using SQL Database Projects in Visual Studio Code with the SQL Database Projects extension to manage schema changes for a Microsoft SQL database in Microsoft Fabric. Two developers, Alice and Bob, are working on separate feature branches. Alice modifies the dbo.SalesOrders table to add a DiscountAmount column, and Bob modifies the same table to add a TaxAmount column. Both developers submit pull requests to merge their changes into the main branch. Alice's pull request is merged first. When Bob attempts to complete his pull request, a merge conflict is detected in the dbo.SalesOrders.sql file. What is the recommended approach for Bob to resolve this conflict before his pull request can be merged?

**Correct answer:** Bob should rebase or merge the latest main branch into his feature branch, manually edit the conflicting dbo.SalesOrders.sql file to include both the DiscountAmount and TaxAmount column definitions, verify the project builds successfully, and then push the resolved changes to update his pull request.

**Explanation (correct option):** The recommended approach is to integrate the latest main branch into the feature branch (via rebase or merge), manually resolve the conflict by editing the SQL file to include both column definitions, confirm the project compiles without errors, and push the updates. This follows standard Git-based CI/CD practices for SQL Database Projects and ensures that all schema changes from both developers are preserved before the pull request is completed.

**Overall explanation:** Merge conflicts in a database project behave exactly like conflicts in any other source file, because the schema is stored as text. The developer whose branch is behind updates it with the latest state of the target branch through a merge or a rebase, which surfaces the conflict locally where it can be resolved. Resolving means editing the object definition so that both intended changes are present, since the goal is a table carrying both new columns rather than one replacing the other. Building the project afterwards is essential, because a syntactically resolvable conflict can still leave an object that no longer compiles. Pushing the resolved branch updates the pull request so validation and review can complete.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: Bob should revert Alice's pull request from the main branch, merge his own pull request first, and then ask Alice to …

#### 146. Udemy Set 3, Q10

**Question**

A data engineering team has created a SQL Database Project in Visual Studio Code for a Microsoft SQL database in Microsoft Fabric. The project folder now contains a project file and the object definition scripts extracted from the database. The team wants schema changes to be reviewed through pull requests and eventually deployed by an automated pipeline. Which action should the team perform first?

**Correct answer:** Initialize a Git repository in the project folder, commit the project file and object scripts, and publish the repository to a remote such as Azure Repos.

**Explanation (correct option):** Version control has to exist before branching, pull requests, or automated builds are possible. Committing the project file together with the object scripts makes the schema itself the reviewable artifact.

**Overall explanation:** A SQL Database Project turns database schema into a set of declarative files, which only becomes useful once those files live in version control. Initializing a repository in the project folder and committing the project file along with every object script establishes the baseline that later work depends on. Publishing that repository to a remote such as Azure Repos then makes the history shared, which is what enables branches, pull requests, and reviewer assignment. Automated builds and deployment gates are configured afterwards, because a pipeline checks out a repository as its first step. Sequencing these steps correctly is the point of this objective.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Correct.

#### 168. Udemy Set 4, Q7

**Question**

A team stores a SQL Database Project in Azure Repos. Changes to files under the folder that holds financial schema objects must be reviewed by the Finance Data Governance group before they can merge into main, and the continuous integration build must run automatically on every pull request that targets main. Which combination of Azure DevOps configurations meets these requirements with the least administrative effort?

**Correct answer:** Apply a branch policy to main that requires a minimum number of reviewers, add an automatic reviewer rule scoped to the financial schema path naming the Finance Data Governance group, and configure the build validation policy so the pipeline runs on pull requests targeting main.

**Explanation (correct option):** Branch policies attach the rules to the protected branch itself, so every pull request into main inherits them. Scoping the automatic reviewer rule to a path applies the governance requirement only to the folder that needs it, and build validation ties the pipeline run to the pull request.

**Overall explanation:** Branch policies are the enforcement point for anything that must happen before code enters a protected branch. A minimum reviewer policy establishes that pull requests cannot complete without approval, and an automatic reviewer rule adds specified people or groups as required reviewers when a pull request touches a matching path, which is how a folder-level governance rule is expressed without restricting the whole repository. Build validation attaches a pipeline to the same policy set so the project is compiled and verified against the merged result before completion is permitted. Because all three settings live on the branch, they apply uniformly regardless of who creates the pull request and require no per-change administration. Choosing branch-level enforcement over notification or repository fragmentation is the design point here.

*Domain (Udemy):* Implement CI/CD by using SQL Database Projects

*My attempt:* Incorrect. Picked: Configure a scheduled pipeline that emails the governance group whenever files in that folder change.

#### Starttest Q2 (starttest.com, ITD version)

**Question**

You have a SQL Database Project named Project1 in a GitHub repository. Each database object is stored in a separate .sql file, and pull requests to main run dotnet build. A pull request merged Column1 into Tables/Table1.sql. Another developer's feature branch adds Column2 to the same file. Git reports a merge conflict when the feature branch is updated from main. You need to prepare the feature branch for pull-request review. The solution must meet the following requirements: preserve both column changes; keep the change isolated in the feature branch; validate the resolved project model. Which sequence should you use?

**Options**

- A. Merge the feature branch directly into main, publish the .dacpac, push main, and rerun the pull request.
- B. Commit Tables/Table1.sql with the conflict markers, publish the .dacpac, push the branch, and rerun the pull request.
- C. Pull main into the feature branch, keep only the feature branch version of Tables/Table1.sql, commit the file, and rerun the pull request.
- D. Pull main into the feature branch, edit Tables/Table1.sql to keep both changes, commit the resolved file, and run dotnet build.

**Correct answer:** D

**Rationale (shown on screen):** The correct sequence pulls main into the feature branch, resolves the conflicting .sql file so both schema changes remain, commits the resolved file, and runs dotnet build to validate the model. Keeping only one version discards a schema change, merging directly into main bypasses the feature-branch pull-request flow, and committing conflict markers leaves the project in an invalid state.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 2.3 Implement CI/CD by using SQL Database Projects.

#### Starttest Q3 (starttest.com, ITD version)

**Question**

You have an SDK-style SQL Database Project named Project1 in a GitHub repository. The local repository is on the main branch, and the remote repository is named origin. The definition for dbo.Table1 is stored in Tables/Table1.sql. You plan to add Column1 to dbo.Table1. You need to create the source-control workflow for the schema change. The solution must meet the following requirements: isolate the change from main; make the change available for pull-request review. Which commands should you run? Drag each command to the correct target. Each command may be used once, more than once, or not at all. Commands: dotnet build; git checkout -b feature/add-column1; git pull origin main; git push origin feature/add-column1; git status; sqlpackage Extract.

**Answer area (targets)**

- Before editing Tables/Table1.sql: git checkout -b feature/add-column1
- After committing the change: git push origin feature/add-column1

**Rationale (shown on screen):** The correct workflow creates a feature branch before editing the schema file and then pushes the committed branch to origin so the change can be reviewed in a pull request. git pull origin main updates a branch but does not isolate the change, git status only reports the working tree state, dotnet build validates the project but does not publish a branch, and sqlpackage Extract creates project artifacts from a database rather than preparing a pull request.

Verify this: the first drop zone was not visible in the screenshots, and the answer is taken from the rationale. Objective: 2.3 Implement CI/CD by using SQL Database Projects.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 83 | certlibrary Q6 | Update the feature branch from main, then open a pull request | git fetch origin; git merge origin/main; gh pr create | Possible repeat of starttest Q3 |
| - | certlibrary Q5 | Question text not captured | Not captured | Needs screenshot; topic unknown |

## 10. Data API builder (REST and GraphQL)

#### 93. Udemy Set 1, Q7

**Question**

A data engineer is configuring Data API builder (DAB) to expose a SQL database table named Products as a REST endpoint. The Products table contains over 500,000 rows, and the team wants to ensure that API consumers can retrieve results efficiently without overloading the database. The engineer needs to configure DAB so that a request which does not specify a page size returns 100 records, and so that consumers can navigate through additional records using the continuation token returned in nextLink. Which property in the Data API builder runtime configuration should the engineer set?

**Correct answer:** Set the runtime.pagination.default-page-size property to 100.

**Explanation (correct option):** Microsoft Learn documents runtime.pagination.default-page-size as the number of records returned when the consumer does not supply an explicit page size with $first (REST) or first (GraphQL); its own default is 100. When the result set is truncated, DAB returns a nextLink containing the $after continuation token, which is exactly the navigation pattern the scenario requires.

**Overall explanation:** Data API builder controls result set size through the pagination section of its runtime configuration, which is set once at the runtime level rather than per entity. Microsoft Learn documents runtime.pagination.default-page-size (default 100) as the number of records returned when a request does not ask for a specific number, which is exactly what the scenario needs. The separate runtime.pagination.max-page-size property (default 100000) bounds what a consumer may explicitly request with $first, so the two work together to protect the database from unbounded reads. When a result set is truncated by pagination, the response carries a nextLink containing an $after continuation token that the client follows to fetch the following page. Distinguishing the default from the ceiling, and both from response-size and caching controls, is the point being tested.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Correct.

#### 108. Udemy Set 1, Q22

**Question**

A data engineer is working with Azure SQL Database and needs to expose specific tables to a modern web application. The development team requires an endpoint that allows client applications to request exactly the fields they need, combine data from multiple tables in a single network call, and avoid the over-fetching and under-fetching problems common with traditional REST APIs. The engineer decides to use Azure API Management (APIM) to publish this endpoint. Which resolver approach should the engineer configure in Azure API Management to meet these requirements?

**Correct answer:** Configure a synthetic GraphQL API in Azure API Management by importing the Azure SQL Database schema, then define resolvers that map GraphQL query fields to SQL queries executed against the database.

**Explanation (correct option):** Azure API Management supports creating synthetic GraphQL APIs where the engineer defines a GraphQL schema and configures resolvers that translate each GraphQL field or query into backend calls—such as SQL queries against Azure SQL Database. This approach directly addresses the requirement to let clients specify exactly which fields they need and retrieve data from multiple tables in a single request, eliminating over-fetching and under-fetching.

**Overall explanation:** A GraphQL surface lets a client specify exactly which fields it wants and retrieve related entities in one request, which is what removes the over-fetching and under-fetching problems the team described. API Management supports this by allowing a schema to be defined and then attaching resolvers to its fields, where each resolver executes a backend operation such as a query against the database. The schema therefore becomes the contract while the resolvers hold the mapping to relational structures, keeping the two concerns separate. Because the gateway handles the protocol, the underlying database is not exposed directly and existing gateway policies for throttling and authentication continue to apply. This resolver-based approach is the supported pattern for exposing relational data as GraphQL through the gateway.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Incorrect. Picked: Configure a SOAP passthrough API in Azure API Management that wraps the Azure SQL Database stored procedures and …

#### 115. Udemy Set 2, Q4

**Question**

A Data API builder configuration exposes a Products entity over REST. Client developers report that they must download the whole collection and filter it in the browser, because the endpoint accepts no way to restrict rows by category or to sort by price. Which change to the entity configuration addresses this?

**Correct answer:** Enable the filtering and sorting capabilities for the entity so that consumers can supply filter and ordering parameters on the request.

**Explanation (correct option):** These capabilities let a caller express a predicate and an ordering as query string parameters, which the runtime translates into a database query. Filtering therefore happens in the database rather than in the browser.

**Overall explanation:** An API that can only return whole collections pushes work to the client and moves far more data than necessary across the network. Data API builder supports request-level filtering, ordering, and field selection, and these capabilities are enabled in the entity configuration rather than being available unconditionally. Once enabled, a consumer supplies a filter predicate and an ordering as query parameters, and the runtime composes the corresponding database query so only matching rows leave the server. Pagination then bounds the size of each response, and the two features work together rather than substituting for one another. Restricting which capabilities an entity exposes is also a safeguard, since unrestricted filtering over an unindexed column can generate expensive scans.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Incorrect. Picked: Add a GraphQL surface to the entity and leave the REST surface unchanged.

#### 167. Udemy Set 4, Q6

**Question**

A Data API builder configuration already exposes Product and Category entities over GraphQL. Client developers report that a Product query cannot navigate to its related Category, so they must issue a second request and join the results themselves. The underlying tables are related by a foreign key. What should be added to the configuration to enable navigation from Product to Category in a single GraphQL query?

**Correct answer:** Add a relationships section to the Product entity that names the target entity, states the cardinality, and identifies the linking fields.

**Explanation (correct option):** Relationships must be declared explicitly so the runtime can expose a navigation field on the Product type. Declaring the cardinality and the source and target fields tells the runtime how to resolve the nested selection into a join.

**Overall explanation:** The value of a GraphQL surface is that a client can express a nested selection and receive exactly the shape it asked for in one round trip. Data API builder does not infer relationships from database metadata, so each navigation must be declared in a relationships section on the entity that will expose it. That declaration names the related entity, states whether the relationship is one-to-one, one-to-many, or many-to-many, and identifies the source and target fields used to link the rows. For many-to-many relationships an additional linking object is named so the runtime can resolve through the junction table. Once declared, the runtime generates the navigation field on the type and translates a nested query into an efficient join rather than multiple requests.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Incorrect. Picked: Define a stored procedure entity that returns products and their categories.

#### 170. Udemy Set 4, Q9

**Question**

A team is deploying Data API builder alongside a web application and must supply the database connection details. The configuration file is committed to source control and is used for local development as well as production. The team wants to avoid storing any credential at all and to follow least privilege. Which approach should they use?

**Correct answer:** Reference an environment variable from the configuration file, and set that variable in each environment to a connection string that authenticates with a managed identity granted only the required database roles.

**Explanation (correct option):** Referencing an environment variable keeps the value out of the committed file and lets each environment supply its own. Authenticating with a managed identity removes the password entirely, and restricting the identity to the roles it needs enforces least privilege.

**Overall explanation:** Configuration that is committed to source control should describe where a value comes from rather than contain it. Data API builder supports referencing environment variables from its configuration file, so the same committed file works in every environment while each supplies its own value at run time. The stronger step is to remove the credential from the picture entirely by authenticating with a managed identity, which the platform issues and rotates without any operator action. Least privilege is then applied on the database side by granting that identity only the roles the API actually needs, typically read and targeted write access rather than ownership. Combining indirection in the configuration with identity-based authentication addresses both the source control exposure and the credential lifecycle in one design.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Incorrect. Picked: Generate a shared access signature and place it in the configuration file.

#### 171. Udemy Set 4, Q10

**Question**

You are configuring Data API builder to expose a dbo.SalesOrders table. The REST endpoint must be reachable at the path /orders and must accept only GET and POST requests. Which entity definition is correct?

**Correct answer:** An entity whose source is dbo.SalesOrders, with a rest object that enables the endpoint, sets path to /orders, and lists get and post in its methods array, followed by a permissions array.

**Explanation (correct option):** The rest object carries the endpoint settings for the entity, where path overrides the default name-based route and the methods array restricts which verbs are accepted. The permissions array is still required because Data API builder denies access to an entity that defines no roles or actions.

**Overall explanation:** Each entity in a Data API builder configuration declares the database object it maps to and then configures each protocol surface independently. Inside the rest object, enabling the endpoint exposes the entity over HTTP, the path property replaces the default route derived from the entity name, and the methods array narrows which verbs the runtime will accept. Restricting verbs at this level is a defence in depth measure that complements, rather than replaces, the permissions array. Permissions remain mandatory because the runtime denies every request against an entity with no role and action defined, which is a frequent cause of unexpected forbidden responses during first deployment. Understanding the separation between routing configuration and authorization configuration is the objective here.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Incorrect. Picked: An entity whose source is dbo.SalesOrders with a top-level path property of /orders and no rest object.

#### Starttest Q1 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 exposed through Data API Builder. Database1 contains: dbo.Order (order headers); dbo.OrderDetail (order lines related by OrderID); dbo.Procedure1 (inserts an order header and order lines in one transaction). A mobile app uses GraphQL. The app must submit orders by using dbo.Procedure1 and retrieve each order with its related order lines in one request. You need to update the Data API Builder configuration. Which configuration should you add?

**Options**

- A. A stored-procedure entity for dbo.Procedure1 as a mutation with read, and a one-to-one relationship from Order to OrderDetail.
- B. A stored-procedure entity for dbo.Procedure1 as a query with execute, and a one-to-many relationship from Order to OrderDetail.
- C. Table entities for Order and OrderDetail with read and create permissions, and no stored-procedure entity.
- D. A stored-procedure entity for dbo.Procedure1 as a mutation with execute, and a one-to-many relationship from Order to OrderDetail.

**Correct answer:** D

**Rationale (shown on screen):** The correct configuration exposes dbo.Procedure1 as a GraphQL mutation with execute permission because it performs database changes, and defines a one-to-many relationship so one order can return related order lines in a single GraphQL request. A query is for read operations, table entities do not use the required stored procedure for transactional order submission, read is not the action for stored-procedure execution, and a one-to-one relationship does not match order lines.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q7 (starttest.com, ITD version)

**Question**

You have a Data API Builder project that contains the following files: dab-config.json; dab-config.Development.json; dab-config.Production.json. The same container image is deployed to development and production. Each environment must load its own Data API Builder configuration file at runtime without renaming files. You need to configure the production deployment to use dab-config.Production.json. Which setting should you configure? Options: A. DAB_ENVIRONMENT; B. ENVIRONMENT; C. ASPNETCORE_URLS; D. DATABASE_CONNECTION_STRING.

**Correct answer:** A (DAB_ENVIRONMENT)

**Rationale (shown on screen):** DAB_ENVIRONMENT is the setting Data API Builder uses to select the environment-specific configuration file that overrides the base configuration at runtime. DATABASE_CONNECTION_STRING can be referenced for credentials, ASPNETCORE_URLS configures hosting URLs, and ENVIRONMENT is not the Data API Builder setting used to select the configuration file.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q8 (starttest.com, ITD version)

**Question**

You have a Data API Builder project for an Azure SQL database named Database1. The API will be hosted behind Azure Static Web Apps. The deployment environment contains a connection string variable named SQL_CONNECTION_STRING. Browser clients will call the API only from https://app1.contoso.com. You need to create the initial Data API Builder configuration. The solution must meet the following requirements: use Azure Static Web Apps authentication; keep database credentials out of the configuration file; expose REST endpoints under /data; disable GraphQL; allow browser calls only from https://app1.contoso.com. How should you configure dab init? Select the appropriate options in the answer area.

**Answer area (options and answers)**

- Database connection: @env('SQL_CONNECTION_STRING') (options shown: hard-coded connection string; @appsetting('SQL_CONNECTION_STRING'); @env('SQL_CONNECTION_STRING'); SQL_CONNECTION_STRING)
- Authentication provider: StaticWebApps (options shown: AzureAD; Simulator; StaticWebApps; Unauthenticated)
- REST path: /data (options shown: /api; /data; /graphql; /rest)

**Rationale (shown on screen):** The correct configuration references the connection string by using @env('SQL_CONNECTION_STRING'), uses the StaticWebApps authentication provider, and sets the REST path to /data. Using the variable name alone or a hard-coded connection string does not correctly keep credentials out of the configuration, @appsetting is not the Data API Builder environment-variable syntax, the other authentication providers do not meet the Azure Static Web Apps requirement, and the other REST paths do not match the required endpoint path.

Not captured: the GraphQL-disable and CORS (allowed origin) fields named in the requirements were not visible in the screenshots, so only the three targets above are recorded. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q10 (starttest.com, ITD version)

**Question**

You have a Data API Builder configuration that contains an entity named Entity1 for the dbo.Table1 table. dbo.Table1 contains the following columns: ProductID (primary key); ProductName; UnitPrice; UnitsInStock. A web app uses GraphQL only. The app queries a collection named products and filters by the fields name, price, and stockQuantity. You need to complete the entity configuration. The solution must meet the following requirements: disable REST for the entity; use the required GraphQL collection name; expose the required client-facing field names. How should you complete the configuration? Select the appropriate options in the answer area.

**Answer area (partial)**

The JSON shown has source (object dbo.Table1, type table), rest (enabled false) and graphql (enabled true, type singular "product", plural <blank>). The field-map key before ": {" is also blank, and the map is ProductID to id, ProductName to name, UnitPrice to price, UnitsInStock to stockQuantity.

- Plural (type.plural): "products" (options shown: "entity1s", "product", "products", "tables")
- Field-map key: "mappings" (options shown: "aliases", "columns", "fields", "mappings")

Verify this: the screenshots show the two drop-down options but no result screen, so these two answers are my inference from the requirements and the Data API Builder mapping syntax, not confirmed by the site. Objective not captured.

#### Starttest Q16 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains a table named dbo.Table1. An application is hosted in Azure Container Apps. Browser and mobile clients can call HTTPS APIs but must not connect directly to Database1. You need to expose dbo.Table1 for application consumption. The solution must meet the following requirements: provide REST and GraphQL endpoints; allow read operations only; minimize custom API code. What should you configure?

**Options**

- A. A .NET minimal API in Azure Container Apps that queries dbo.Table1
- B. Data API Builder in Azure Container Apps with dbo.Table1 as a read-only entity
- C. A local Data API Builder container from the MSSQL extension
- D. A Fabric API for GraphQL item connected to Database1

**Correct answer:** B

**Rationale (shown on screen):** The correct configuration is Data API Builder in Azure Container Apps with dbo.Table1 defined as a read-only entity because it can expose Azure SQL objects through REST and GraphQL endpoints with minimal custom code. A .NET minimal API requires custom API implementation, a Fabric API for GraphQL does not match the Azure Container Apps hosting requirement for this Azure SQL API layer, and a local Data API Builder container is for local development rather than a deployed client-facing API.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q55 (second set, on-screen Q9)

**Question**

You have a Data API Builder configuration that has a global cache TTL of 5 seconds. An entity named Entity1 is exposed by REST. Entity1 receives repeated queries. The application runs across multiple instances and uses a distributed cache. You need to configure caching for Entity1. The solution must meet the following requirements: cache responses for one minute; share cached responses across instances; override the global TTL for this entity. How should you configure caching?

**Answer area (options shown: TTL 0, 5, 60, omitted; cache level L1, L1L2, None, omitted)**

- TTL: 60
- Cache level: L1L2

**Rationale (shown on screen):** The correct TTL is 60 because the entity must cache responses for one minute instead of inheriting the global 5-second value. The correct cache level is L1L2 because the application uses a distributed cache and cached responses must be shared across multiple instances. L1 is in-memory only, 5 or omitted would not meet the one-minute requirement, and disabling or omitting the cache level would not meet the shared-cache requirement.

Verify this: the selected dropdown values were not visible in the captured images, so both answers are taken from the rationale. Objective: 2.4 Integrate SQL solutions with Azure services.

#### Starttest Q61 (second set, on-screen Q18)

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

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| - | examtopics Q8 | DAB init with connection string from environment | B: --connection-string "@env('MSSQL_CONNECTION_STRING')" | Check against master Q8 |
