# Pending merge 5: starttest Q45 to Q50 (screenshot batch of 13)

Checked by content against the master and study guide:
- Q45 (order-line view): already in merge-4 (replaces the partial Starttest Q35 block in the master).
- Q46 (Sales.Orders RANGE RIGHT partitioning, switching, aligned indexes; answer D is "monthly OrderDate partitions, clustered primary key on (OrderID, OrderDate), aligned IX_Orders_Customer index"): NOT a confirmed repeat. The master's Starttest Q5 has different options (answer C). Treat as NEW. Full transcription still needed from the screenshot (not written in this file).
- Q47 (GitHub Copilot MCP endpoint and permissions): repeat of master Starttest Q33. Skipped.
- Q48 (three-row trailing moving average window): repeat of Starttest Q30 in the study guide (first set). Skipped.
- Q49 (Fabric MCP Server, enable only Agent1): repeat of master Starttest Q36. Skipped.
- Q50 (DDL trigger for schema change logging): NEW. Master has only a summary row (74). Full block below.

---

#### Starttest Q50 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named SalesDB that contains a table named dbo.SchemaChangeLog. Deployment pipelines create, alter, and drop tables in SalesDB. The pipelines must not call a logging procedure directly. You need to log the submitted T-SQL command text for table schema changes. The solution must meet the following requirements: capture table create, alter, and drop events; exclude view, index, statistics, and security changes; run automatically in SalesDB. What should you configure?

**Options**

- A. A database-scoped DDL trigger for DDL_TABLE_VIEW_EVENTS that writes values from EVENTDATA().
- B. A database-scoped DDL trigger for CREATE_TABLE and ALTER_TABLE that writes values from EVENTDATA().
- C. A database-scoped DDL trigger for DDL_DATABASE_LEVEL_EVENTS that writes values from EVENTDATA().
- D. A database-scoped DDL trigger for DDL_TABLE_EVENTS that writes values from EVENTDATA().

**Correct answer:** D

**Rationale (shown on screen):** The correct configuration uses a database-scoped DDL trigger for DDL_TABLE_EVENTS because that event group captures table create, alter, and drop events in the current database, and EVENTDATA() provides the event details and submitted T-SQL command text. The table-and-view event group is too broad because it also includes view, index, and statistics events. The database-level event group is broader still and can include security and other schema events. The explicit create-and-alter configuration is incomplete because it omits table drop events.

Screen result: D marked correct; A, B and C marked incorrect. Objective: 1.2 Implement programmability objects.
