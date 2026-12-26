# DP-800: starttest items pending merge into the master bank

The master doc (`claude/dp-800-master-question-bank.md`) is too large to edit in one session, so these five complete starttest blocks are held here. Each block should replace the summary-only row named under it, and go into the section named. The count lines in the master need updating when merged.

| Item | Merge into | Replaces summary row |
|---|---|---|
| Starttest Q49 (model characteristics) | Section 7 | row 49 |
| Starttest Q50 (ticket embedding columns) | Section 8 | row 50 |
| Starttest Q51 (Query Store regressed queries) | Section 21 | row 51 |
| Starttest Q52 (usp_CancelOrder deadlock) | Section 14 | row 52 |
| Starttest Q53 (Server1 auditing) | Section 13 | row 53 |

Also note: the Q4 (Customers SELECT), Q5 (Sales.Orders partitioning) and Q15 (MCP Server1) screens in this batch repeat items already in the master. Q15's rationale matches the existing block, so no change there.

---

#### Starttest Q49 (starttest.com, ITD version)

**Question**

You have an Azure SQL database solution named Database1 that calls external models from T-SQL for two text-only workloads: an embedding workload that processes 80,000 short text rows per hour, and a RAG chat workload that answers complex support questions from retrieved article chunks. You need to choose a model characteristic for each workload. The solution must meet the following requirements: minimize latency and token cost for embedding generation; prioritize response quality for RAG answers; avoid capabilities that are unnecessary for text-only inputs. Which model characteristics should you use? Drag the appropriate characteristics to the correct workloads. Each characteristic may be used once, more than once, or not at all.

**Characteristics:** Larger context-window model; Larger reasoning model; Multimodal model; Smaller focused model; Structured-output model.

**Answer area (targets)**

- Embedding generation: Smaller focused model
- RAG answer generation: Larger reasoning model

**Rationale (shown on screen):** The embedding workload should use a smaller focused model because it processes high-volume short text and must minimize latency and token cost. The RAG answer workload should use a larger reasoning model because response quality for complex support questions is prioritized and the request volume is low. A multimodal model is unnecessary for text-only inputs, a larger context-window model is not the main requirement, and a structured-output model is useful for schema-aligned responses but is not required by either workload.

Verify this: the drop zones were not visible in the screenshots, so both answers are taken from the rationale. Objective: 3.1 Design and implement models and embeddings.

---

#### Starttest Q50 (starttest.com, ITD version)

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

---

#### Starttest Q51 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1. Query Store is enabled. A new application version was deployed on Tuesday. On Thursday, users report that the order history page is slower than before the deployment. You need to use performance history to evaluate the change. The solution must meet the following requirements: find queries whose average duration regressed after the deployment; review CPU, duration, and execution count trends in the Azure portal. Which features should you use? Drag each feature to the correct requirement. Each feature may be used once, more than once, or not at all.

**Features:** Queries With High Variation; Query Performance Insight; Query Wait Statistics; Regressed Queries; Top Resource Consuming Queries.

**Answer area (targets)**

- Find regressed queries: Regressed Queries
- Review portal runtime trends: Query Performance Insight

**Rationale (shown on screen):** The correct feature for finding affected queries is Regressed Queries because it compares runtime metrics across time windows and identifies queries whose duration or other metrics became worse after a change. Query Performance Insight is the correct feature for reviewing CPU, duration, and execution count trends in the Azure portal. Top Resource Consuming Queries identifies high-usage queries but does not specifically identify regressions, Queries With High Variation surfaces fluctuating performance, and Query Wait Statistics groups waits rather than showing the required portal trends.

Verify this: the drop zones were not visible in the screenshots, so both answers are taken from the rationale. Objective: 2.2 Optimize database performance.

---

#### Starttest Q52 (starttest.com, ITD version)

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

---

#### Starttest Q53 (starttest.com, ITD version)

**Question**

You have an Azure SQL logical server named Server1 that hosts production databases. New databases are added to Server1 regularly. The security team monitors audit records by using KQL queries and alert rules. You need to configure auditing for Server1. The solution must meet the following requirements: include current and future databases; minimize per-database administration; support query-based alerting. How should you configure auditing? Select the appropriate options in the answer area.

**Answer area (options shown; selections not captured)**

- Policy scope: Database-level auditing; Server-level and database-level auditing; Server-level auditing; Table-level auditing
- Audit destination: Azure Blob Storage; Event Hubs; Log Analytics workspace; Microsoft Purview

**Correct answers (from rationale):** Server-level auditing and Log Analytics workspace.

**Rationale (shown on screen):** The correct configuration uses server-level auditing because it covers databases on the logical server, including databases added later, while minimizing per-database administration. A Log Analytics workspace is the correct destination because the security team needs KQL queries and alert rules over audit records. Database-level auditing would require per-database configuration, using both server-level and database-level auditing is unnecessary, and table-level auditing is not the policy scope for this configuration. Azure Blob Storage and Event Hubs can receive audit logs but do not directly meet the KQL-based alerting requirement, and Microsoft Purview is not the audit destination.

Verify this: the selected dropdown values were not visible in the captured images, so both answers are taken from the rationale. Objective: 2.1 Implement data security and compliance.
